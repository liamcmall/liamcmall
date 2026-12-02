# Liam Cullen

I build Power BI semantic models for manufacturing, pricing and member-services teams, and I check that every total ties back to the source before anyone uses it.

Most of that work is on company data, so it lives on my site as write-ups with redacted screenshots: [liamcullenmall.com](https://liamcullenmall.com)

- Packaging-fee (EPR) model: a star schema at shipped-line grain that showed the old estimate was 11 times too low
- Qlik to Power BI migration: 1,040 of 1,040 sales checks matched before cutover
- Plant on-time, in-full analysis: a bridge-table model so jobs on two machines aren't counted twice
- Customer price list generator: Python and SQL Server, 63 workbooks rebuilt nightly from ERP pricing rules
- Salesforce to Dynamics 365: a member-services data model rebuilt in Dataverse

What's on GitHub is work I can share in full. Right now that's [snowflake-dbt-fulfillment](https://github.com/liamcmall/snowflake-dbt-fulfillment), a dbt project I'm building to learn Snowflake. Its tests reconcile every mart back to the source, and a script plants bugs to show the tests fail when they should.

Tools: Power BI, DAX, Power Query, Tabular Editor 3, DAX Studio, SQL Server, Python, Microsoft Fabric, Dataverse, Dynamics 365, Power Apps, Power Automate

[LinkedIn](https://www.linkedin.com/in/liamcullenmall/)
