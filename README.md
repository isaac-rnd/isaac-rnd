# Isaac A

**Software Engineer · Applied AI & Data Platforms**  
Bengaluru, India · [LinkedIn](https://www.linkedin.com/in/rndisaac/) · [Portfolio](https://rndisaac.com/) · [Email](mailto:isaacinfrastructure@gmail.com)

At msg, I build pipelines that process vehicle sensor data in real time with **Apache Flink** and in batches with **Apache Spark**. I also develop tools for **AI coding agents**, including reusable instructions and Model Context Protocol (MCP) integrations.

## [Standing Rule](https://github.com/isaac-rnd/standingrule)

**Would you delete `if zone == 7: days += 2`?** In my demo, island customers get two extra days to return a parcel because the winter ferry runs every other day.

I maintain Standing Rule, an open-source Python CLI that links code to the business rules behind it. It shows coding agents the rule a human owner confirmed and tells reviewers which other files follow it.

I [tested how agents decide](https://github.com/isaac-rnd/standingrule/blob/main/docs/results.md) whether to keep code, remove it or ask for clarification. In 36 synthetic cases, a smaller model got **35 right with linked rules** and **26 with plain documentation**. A stronger model got all 12 of its cases right either way.

[Watch the 76-second film](https://isaac-rnd.github.io/standingrule/#film) · [See how agents get context](https://github.com/isaac-rnd/standingrule/blob/main/docs/agents.md) · [Read the tests](https://github.com/isaac-rnd/standingrule/blob/main/tests/test_agents.py)

## More projects

- **[Predictive Maintenance](https://github.com/isaac-rnd/predictive-maintenance-system)** — A Python prototype that processes engine telemetry from Kafka, flags anomalies with a classifier and uses Cohere to draft maintenance reports.
- **[SynthForge](https://github.com/isaac-rnd/SynthForge)** — A [browser prototype](https://isaac-rnd.github.io/SynthForge/) that generates repeatable test data from SQL, Avro and Protobuf schemas.
- **[ADAS Scenario Generator](https://github.com/isaac-rnd/ADAS-scenario-generator)** — A Three.js simulator for replaying scripted driving scenarios and inspecting collisions and lane deviation.

## Stack

- **Software** · Python, Java, SQL, TypeScript, Spring Boot
- **Data platforms** · Flink, Spark, Kafka, Databricks, Azure, Kubernetes
- **Generative AI** · LangGraph, MongoDB Atlas Vector Search, retrieval-augmented generation (RAG), MCP
