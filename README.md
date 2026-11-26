🇮🇳 Digital India Progress Analytics


📊 An interactive Business Intelligence and Data Analytics project
designed to explore India's digital development through available data
on scheme funding, beneficiaries, geography, and digital transactions.
⚠️ Disclaimer: Academic / Portfolio Analytics Project --- Not an
Official Government of India Website.

📌 Project Overview
Digital India Progress Analytics transforms structured Excel and CSV
data into an interactive analytics dashboard. It helps users explore
available records through key performance indicators (KPIs), charts,
geographic analysis, scheme-level comparisons, transaction analysis, and
data-driven observations.

All displayed metrics and insights should be calculated from the
uploaded dataset. The project does not use invented figures or claim
official government endorsement.
🎯 Project Objectives
- 📈 Make Digital India-related data easier to explore.
- 💰 Analyze available funding and utilization measures.
- 👥 Explore beneficiary data and geographic distribution.
- 🗺️ Compare results across states, districts, schemes, and ministries
  when those fields exist.
- 🔎 Provide interactive filters and geographic drilldown.
- 💡 Present data-driven observations with clear analytical
  limitations.
🧭 Dashboard Pages
The application is organized into five main pages:
1️⃣ Overview
- 📊 Summary KPIs based on measures available in the dataset.
- 📉 Funding, beneficiary, and transaction trends where supported.
- 🌐 Regional comparisons and high-level observations.
- 📅 Year-over-year comparisons only when multiple years are
  available.
2️⃣ Geography
- 🗺️ State-level geographic comparison.
- 📍 State-to-district drilldown when geographic fields are available.
- 🔍 Searchable and sortable state/district data table.
- 📊 Metric selection for supported measures.
- 🏙️ City-level or Urban/Rural analysis only when those fields exist
  in the source data.
3️⃣ Schemes & Funding
- 💰 Scheme-wise funding and utilization analysis.
- 👥 Beneficiary comparisons where available.
- 📍 Allocation comparisons by state, region, or district when
  supported.
- 📊 Funding-versus-beneficiary visual analysis.
- ℹ️ Correlation must not be interpreted as proof of causation.
4️⃣ Impact & Transactions
- 👥 Beneficiary analysis by available dimensions.
- 💳 Transaction count, transaction value, and average transaction
  value when valid fields exist.
- 📈 Time trends when date, year, or quarter fields are available.
- 📋 Interactive transaction-level table, subject to the source data.
5️⃣ AI Insights
- 🤖 Short observations generated from the currently filtered dataset.
- 🧾 Each insight distinguishes facts, observations, and possible
  interpretations.
- 🚫 No unsupported figures or causal claims.
- ℹ️ AI-generated observations should be reviewed against the
  underlying data.
🎛️ Global Filters and Interactions
Planned global filters:
- 📅 Year
- 🗓️ Quarter
- 🏛️ Ministry
- 📑 Scheme
- 🌎 Region
- 🗺️ State
- 📍 District
- 🚦 Status
The dashboard is also designed to support search, filter reset,
cross-filtering, tooltips, sorting, pagination, and state-to-district
drilldown. Only filters supported by the uploaded dataset should be
enabled.
📂 Dataset
Supported input formats: .xlsx, .xls, and .csv

The application is designed to:
1. 📥 Read the uploaded file and identify available worksheets or
   columns.
2. ✅ Validate the file and detect usable fields.
3. 🔢 Report the number of records and available columns.
4. 🧹 Identify missing or invalid values.
5. 📊 Calculate KPIs and visualizations from actual records.
6. ⚠️ Explain unavailable metrics rather than filling gaps with assumed
   values.
Dataset status: Add the verified source, coverage period, worksheet
names, and field definitions after inspecting the final dataset.

Do not assume that the dataset contains city, Urban/Rural, funding,
beneficiary, or transaction fields. These analyses should appear only
when the corresponding fields are present and valid.
🛠️ Technology Stack
Planned technology stack:
- ⚛️ React
- 📘 TypeScript
- 🎨 Tailwind CSS
- 📑 Client-side Excel and CSV parsing
- 📊 Interactive charts and geographic visualizations
- ☁️ Hatchable hosting and AI integration
The final implementation should document the exact libraries and
versions used.
🔍 Data Quality and Methodology
The dashboard should provide a data-quality summary containing, where
available:
- 🧮 Total records
- 🗺️ Number of states and districts
- 📑 Number of schemes and ministries
- 📅 Years covered
- ⚠️ Missing-value counts
- 🏷️ Available fields
- 📝 Data limitations and calculation notes
🧾 Calculation Notes
- Utilization Percentage = (Funds Utilized ÷ Funds Released) ×
  100, when both measures are available and the denominator is valid.
- Average Transaction Value = Total Transaction Value ÷
  Transaction Count, when both measures are available and the count is
  greater than zero.
- Year-over-Year Change = ((Current Period Value − Previous Period
  Value) ÷ Previous Period Value) × 100, only when comparable periods
  and valid values exist.
Calculations should handle missing values, zero denominators, duplicate
records, and inconsistent data types explicitly. The dashboard should
disclose any cleaning or transformation applied.
🚀 Getting Started
1. 🌐 Open the deployed application.
2. 📤 Upload a supported Excel or CSV dataset.
3. 🔎 Review the detected worksheets, columns, and validation summary.
4. ✅ Confirm that the available fields support the analyses you want
   to explore.
5. 🎛️ Apply filters and navigate through the five dashboard pages.
6. 📊 Review the data-quality and methodology information before
   interpreting results.
🔗 Deployment URL: Add the verified Hatchable application URL here.
🗂️ Repository Structure
Update this example to match the actual repository before publishing:
digital-india-progress-analytics/
├── public/
├── src/
│   ├── components/
│   ├── pages/
│   ├── data/
│   ├── utils/
│   └── ...
├── README.md
└── package.json
🖼️ Dashboard Screenshots
Add current screenshots of these pages:
- 🏠 Overview
- 🗺️ Geography
- 💰 Schemes & Funding
- 💳 Impact & Transactions
- 🤖 AI Insights
⚠️ Limitations
- Dashboard coverage depends on the fields and quality of the uploaded
  dataset.
- Geographic maps require valid state or district identifiers and
  appropriate geographic boundaries.
- Time-based comparisons require valid date, year, or quarter fields.
- AI-generated insights are analytical assistance, not official
  conclusions.
- Relationships between funding, utilization, beneficiaries, and
  transactions do not establish causation.
- This project is not an official Government of India service or
  source of government advice.
🔮 Future Improvements
- 🧹 Expand validation and data-cleaning reports.
- 🗺️ Add more robust geographic matching and drilldown.
- 📤 Improve accessible chart descriptions and export options.
- 🧪 Add automated data-quality checks and test coverage.
- 📚 Add reproducible calculation documentation.
👩‍💻 Author
Harshada Mali
🎓 Integrated MCA Student | 📊 Data Analytics & Business Intelligence
🔗 https://www.linkedin.com/in/harshada-mali-0318642a1/
🔗https://github.com/harshadamali14-rgb

📄 License
Choose and add a license before making the repository public. Do not
imply that third-party datasets or source material are covered by a
license you do not own.
