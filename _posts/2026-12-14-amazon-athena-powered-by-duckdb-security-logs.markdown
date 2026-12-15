---
layout: post
title:  "Amazon Athena powered by DuckDB: What It Means for Security Teams"
date:   "2026-12-14"
author: Richard Fan
toc:    true
tags:   aws security athena duckdb
---

![Cover Image](/assets/images/6f559129-6cd9-4451-b58b-741a1ca9ec1a.jpeg)

Amazon Athena powered by DuckDB is one of my [favourite announcements at AWS re:Invent 2026](https://www.aboutamazon.com/news/aws/amazon-athena-duckdb-faster-analytics-queries){:target="_blank"}.

Athena might not be loved by everyone, but it is everywhere. Every time we talk about big data, we mention S3. And every time people ask how we can query the data from S3, Athena is at the top of the list.

I also use Athena extensively, mainly for security logs.

## How I handle security logs today

As we all know, security is always a cost center, not a revenue generator. So when it comes to security log storage, it needs to be cheap. But on the other hand, when a security incident comes, getting the relevant logs becomes urgent. So finding the right balance is tricky. We can't spend a million dollars storing hundreds of TB of security logs in an expensive SIEM platform. We also can't just store them in S3 and ask SOC analysts to find the right file themselves during a 2am incident investigation.

Right now, our solution is as follows:
1. A self-hosted log ingress point using [Vector](https://vector.dev){:target="_blank"}

   [Sigma rules](https://sigmahq.io/sigma/){:target="_blank"} written by the SOC team also apply to these events, with useful matches sent to SIEM for analysis and alerts

2. All logs go to S3, regardless of whether they hit the rules

3. An [Amazon Glue crawler](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html){:target="_blank"} to infer the data schema and create an Athena table for each log source

4. During incident response, the SOC team uses Athena to narrow the scope of the investigation

   (e.g. "Put*" events in account X in us-east-1 from 8am to 11am, etc.)

5. The results are sent to SIEM for further analysis

The problems we are trying to tackle are:
1. SIEM ingestion costs are too high for us to simply send all security logs in
2. The same cost problem means we can't simply ingest historical logs during an investigation. We need to narrow down the logs before sending them to SIEM.
3. We are not data engineers. We don't have the expertise or resources to maintain a database for the security logs.

## Where Athena engine v3 slows me down

Amazon Athena, S3 and Glue are simple and cheap. It's not a full data analytics platform, but it's enough to extract small but useful amounts of data for further investigation.

But with [Athena engine version 3](https://docs.aws.amazon.com/athena/latest/ug/engine-versions-reference-0003.html){:target="_blank"}, we always face two issues:
1. Trino presents nested fields in an unparseable format

   It is shown as `{key1=value1, key2=value2}` (no quotes). If a value contains commas, it breaks the downstream parser.

   I know there are query tricks to turn the result into JSON, but SOC members don't want to write complex queries. They just want raw data they can use in the SIEM at 2am.

   Right now, we solve the issue by splitting all nested fields into their own columns. That means a lot of maintenance work across hundreds of different data sources.

2. Performance is bad on big datasets. If we want to extract a broader range of security logs, it is sometimes impossible because Athena throws a timeout error.

## What DuckDB changes

So, how do I see the DuckDB announcement?

1. The result data format now uses [Apache Arrow](https://docs.aws.amazon.com/athena/latest/ug/duckdb-query-results-read.html){:target="_blank"}. That means nested objects are no longer rendered as flattened, unparseable strings, but as quoted values that our parser can read.

2. DuckDB's [AI agent support](https://www.duckdb.org/2026/10/09/agent-mode){:target="_blank"} means our local agent can explore the data and iterate much faster. That is very important during an incident investigation, when the direction and scope keep changing every minute.

3. The better performance means we can query larger datasets.

## What still does not work in preview

The DuckDB engine on Amazon Athena still has some limitations because it is still in preview:
1. Support for [serializers/deserializers (SerDes)](https://docs.aws.amazon.com/athena/latest/ug/duckdb-data-formats.html){:target="_blank"} is still limited

   For me, the biggest gap is CloudTrail. CloudTrail tables use `CloudTrailInputFormat` or `CloudTrailSerde`, and they are not supported yet.

2. [Lake Formation](https://docs.aws.amazon.com/athena/latest/ug/duckdb-permissions.html#athena-duckdb-permissions-lake-formation-tables){:target="_blank"} is not yet supported on DuckDB. If your S3 location is registered with Lake Formation, you cannot query it with DuckDB yet.

Further reading: [Use Amazon Athena, powered by DuckDB](https://docs.aws.amazon.com/athena/latest/ug/use-duckdb.html){:target="_blank"} and [DuckDB Scales and DuckDB in Amazon Athena](https://duckdb.org/2026/12/01/duckdb-scales.html){:target="_blank"}.
