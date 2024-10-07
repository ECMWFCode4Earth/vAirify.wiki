## vAirify Wiki

[Home](./Home)

<details>
  <summary>Getting Started and Overview</summary>
  <br />

  * [Product Description](./Product-Description)
  * [Roles and Responsibilities](./Roles and Responsibilities)
  * [User Roles and Goals](./User-Roles-&-Goals)
  * [Architectural Design](./Architectural-Design)
  * [Iterations](./Iterations)
  * [Decision Records](./Decision-Records)
  * [Summary Page Explanation](./Summary-Page-Explanation)
  * [Deployment Guide](./Deployment-Guide)
  * [Working Practices](./Working-Practices)
  * [Q&A](./Q&A)

  <br />
</details>

<details>
  <summary>Investigations and Notebooks</summary>
  <br />

  * [CAMs Schema](./CAMS-Schema)
  * [Exploratory Notebooks](./Exploratory-Notebooks)
  * [Forecast ETL Process](./Forecast-ETL-Process)
  * [In Situ air pollution data sources](./In-Situ-air-pollution-data-sources)
  * [Notebook: OpenAQ data overview](./Notebook:-OpenAQ-data-overview)
  * [Notebook: Unit conversion](./Notebook:-Unit-conversion)
  * [Data Archive Considerations](./Data-Archive-Considerations)

  <br />
</details>

<details>
  <summary>Testing</summary>
  <br />

  * [Test Strategy](./Vairify-Test-Strategy-1.4)
  * [Test Basics](./Automated-System-Tests)
  * [Playwright UI Testing](./Playwright-UI-testing)
  * [Playwright Snapshot Testing](./Playwright-snapshot-testing)

  <br />
</details>

<details>
  <summary>Manual Test Charters</summary>
  <br />

  * [Charter 1 (Comparing ECMWF forecast to database values)](./Charter-1:-Explore-forecast-database-with-reference-to-latest-air-quality-forecasts-for-the-list-of-the-CNN-cities-to-discover-if-pollutant-values-are-correct-for-given-cities.)
  * [Charter 2 (Backend performance)](./Charter-2:-Explore-backend-performance-to-discover-surprises)
  * [Charter 3 (Forecast range implementation)](./Charter-3:-Explore-retrieved-forecast-range-using-different-cities-to-discover-if-range-is-implemented-correctly)
  * [Charter 4 (In situ bad data)](./Charter-4:-source,-entity,-sensor_type-exploration)
  * [Charter 5 (Filtering ppm units)](./Charter-5:-Explore-the-in-situ-database-in-conjunction-with-Postman-to-discover-if-the-correct-data-is-being-filtered-based-on-units)
  * [Charter 7 (Forecast API input validation)](./Charter-7:-Explore-forecast-data-API-with-different-inputs-to-discover-input-validity)
  * [Charter 8 (Forecast API database sizes)](./Charter-8:-Explore-forecast-data-API-using-different-sized-databases-to-discover-performance-and-accuracy)
  * [Charter 9 (Measurements summary API input validation)](./Charter-9:-Explore-Summary-In-Situ-API-with-creative-parameters-and-headers-to-discover-surprises)
  * [Charter 10 (Seeding bad data)](./Charter-10:-Explore-seeding-mongoDB-documents-to-discover-surprises-when-API-retrieves-documents.)
  * [Charter 11 ()Measurements API input validation](./Charter-11:-Explore-GET--air‐pollutant-measurements-In-Situ-API-with-creative-parameters-and-headers-to-discover-surprises)
  * [Charter 12 (Validating echart plot accuracy)](./Charter-12:-Explore-e%E2%80%90chart-graph-with-mongoDB-to-validate-plot-accuracy)
  * [Charter 13 (Explore UI after data outage)](./Charter-13:-Explore-UI-after-data-outage-to-verify-display)
  * [Charter 14 (City page address)](./Charter-14:-Explore-city-page-address-to-find-surprises.)
  * [Charter 15 (BugFix diff 0 calculation)](./Charter-15:-Explore-summary-page-with-different-forecast-base-times-to-discover-reliability-of-diff-'0'-calculation)
  * [Charter 16 (City page chart data mocking)](./Charter-16:-Explore-city-page-charts-with-mocked-data-to-ensure-accuracy)
  * [Charter 17 (Summary table logic)](./Charter-17:-Explore-summary-page-with-'Summary-Page-Explanation'-to-discover-if-table-logic-is-as-described)
  * [Charter 18 (AQI chart colour banding)](./Charter-18-:-Explore-AQI-thresholds-with-ECMWF-AQI-chart-to-ensure-plot-accuracy.)
  * [Charter 19 (City page screen sizes)](./Charter-19-Explore-the-City-Page-UI-with-different-screen-sizes-and-data-volumes-to-discover-surprises)
  * [Charter 20 (Date picker)](./Charter-20:-Explore-the-City-and-Summary-page-with-the-datepicker-to-discover-surprises)
  * [Charter 21 (Graph consistency)](./Charter-21:-Explore-the-AQI-graph-in-reference-to-the-other-graphs-to-discover-inconsistencies)
  * [Charter 22 (High measurement values)](./Charter-22:-Explore-high-measurement-values)
  * [Charter 23 (ppm -> µg m³)](./Charter-23-:-Manual-testing-of-interpolating-surface-temperature-and-pressure-values-from-CAMS-data-to-use-in-converting-OpenAQ-ppm-to-µg-m³)
  * [Charter 24 (Textures API input validation)](./Charter-24-Explore-textures-API-using-different-inputs-to-detect-issues)
  * [Charter 25 (Graph line colours)](./Charter-25:-Line-Colours)
  * [Charter 26 (Fill in gaps in forecast)](./Charter-26-Explore-fill-in-gaps-methods-with-forecast-etl-script-to-discover-surprises)
  * [Charter 27 (Graph behaviour with mock data)](./Charter-27:-Explore-In‐situ-forecast-plots-with-manual-calculation-to-validate-plot-accuracy)
  * [Charter 28 (Summary table accuracy)](./Charter-28:-Explore-production-summary-table-with-reference-to-the-database-to-discover-accuracy)
  * [Re‐execute: Charter 28](./Re‐execute:-Charter-28:-Explore-production-summary-table-with-reference-to-the-database-to-discover-accuracy)
  * [Charter 29 (Fill in gaps in situ)](./Charter-29:-Explore-QA-local-database-with-deleted-items-to-discover-if-fill-in-gaps-method-is-working-as-anticipated)
  * [Charter 30 (Forecast window)](./Charter-30:-Explore-forecast-window-with-seeded-database-data-to-ensure-correct-functionality)
  * [Charter 31 (UI screen sizes)](./Charter-31:-Explore-the-UI-with-different-screen-sizes-browsers-to-discover-UX-surprises)

  <br />
</details>
