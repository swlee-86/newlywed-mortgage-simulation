# Can Newlyweds in Korea Buy an Apartment with a Mortgage? — Simulation Code and Input Data

This repository contains the simulation code and input data for the following manuscript:

> Lee, S., & Kim, T. *Can Newlyweds in Korea Buy an Apartment with a Mortgage? A Simulation Based on Historical Data for Seoul and Six Metropolitan Cities.* Submitted to *Sustainability* (MDPI).

- Archived version (Zenodo): https://doi.org/10.5281/zenodo.25064585 (v1.0.0; all versions: https://doi.org/10.5281/zenodo.25064584)
- Authors: Sunwoo Lee (ORCID: 0009-0009-4423-8962) and Taekyung Kim (ORCID: 0000-0001-5089-2914), Department of Big Data Analytics, School of Management, Kyung Hee University, Seoul, Republic of Korea
- Contact: Sunwoo Lee (isun01@khu.ac.kr), for questions about the code and data

The simulation calculates the equity that college-educated, dual-income couples who married in Seoul and six metropolitan cities (Busan, Daegu, Incheon, Gwangju, Daejeon, Ulsan) between 2021 and 2025 accumulated from their first job. It then determines whether that equity, together with the borrowing capacity allowed by the mortgage regulations of the year of marriage, was sufficient to buy a standard-size (83–85 m² of exclusive floor area) apartment.

## Repository structure

```
README.md
LICENSE                           MIT License (code)
simulation.ipynb                  Simulation code (Google Colab notebook)
data/
  wage_2009_2019.xlsx             Wages by education, sex, age and experience, 2009–2019
  wage_2020_2025.xlsx             Same table, 2020–2025
  region_wage.xlsx                Monthly average wages of regular workers by province
  hh_2006_2018.xlsx               Household income and expenditure, 2006–2018 (quarterly)
  hh_exp_2017_2018.xlsx           Household expenditure (expenditure survey), 2017–2018
  hh_2019_2025.xlsx               Household income and expenditure, 2019–2025 (quarterly)
  grad_months.xlsx                Time to college graduation
  firstjob_months.xlsx            Time to first job after leaving school
  marriage_age.xlsx               Average age at first marriage by province
  deposit_rate.csv                Time deposit rates of deposit banks (new transactions)
  kospi.xlsx                      KOSPI month-end closing price
  mortgage_rate.xlsx              Household and mortgage loan rates of deposit banks
  apt/{region}/apt_{year}.csv     Apartment sale transactions, 7 regions x 2021–2025 (35 files)
```

Region folders: `seoul`, `busan`, `daegu`, `incheon`, `gwangju`, `daejeon`, `ulsan`.

## Data files

The input files are the files downloaded from the providers, kept in their original form and language (Korean). Only the file names were changed to English. `deposit_rate.csv` was saved as CSV from the downloaded Excel file because the original file could not be read due to a file-format error; its contents are unchanged. A glossary of the Korean labels used by the code is given below.

### 1. Wages

**wage_2009_2019.xlsx, wage_2020_2025.xlsx**
- Provider: Ministry of Employment and Labor, Survey on Labor Conditions by Employment Type (via KOSIS)
- Table: Wages and working conditions by education, age group, years of experience and sex
- Table ID: DT_118N_PAYM36 (2009–2019), DT_118N_PAYM46 (2020–2025)
- URL: https://kosis.kr/statHtml/statHtml.do?orgId=118&tblId=DT_118N_PAYM36 and https://kosis.kr/statHtml/statHtml.do?orgId=118&tblId=DT_118N_PAYM46
- Downloaded: 10 November 2026
- Contents: total monthly wages, monthly earnings, special earnings (KRW thousand) and number of workers by education (junior college, university or higher), sex, age band and experience band (less than 1 year, 1–3, 3–5, 5–10 years)
- Use: total monthly wages of junior college and university graduates, weighted by the number of workers, by sex, age band and experience band

**region_wage.xlsx**
- Provider: Ministry of Employment and Labor, Labor Force Survey at Establishments (provided via KOSIS)
- Table: Monthly average wages and wage growth (by province)
- Table ID: DT_1YL15006
- URL: https://kosis.kr/statHtml/statHtml.do?orgId=101&tblId=DT_1YL15006
- Downloaded: 10 November 2026
- Period in file: 2011–2026; period used: 2011–2025
- Contents: average monthly wages (KRW) of regular workers in establishments with five or more regular workers, as of April of each year, for the nation, Seoul and the six metropolitan cities
- Use: regional wage ratio = provincial wage / national wage

### 2. Saving rates

**hh_2006_2018.xlsx**
- Provider: Ministry of Data and Statistics, Household Income and Expenditure Survey (via KOSIS)
- Table: Monthly average household income and expenditure per household by age of household head (nationwide, one or more persons)
- Table ID: DT_1L9E120
- URL: https://kosis.kr/statHtml/statHtml.do?orgId=101&tblId=DT_1L9E120
- Downloaded: 10 November 2026
- Period in file: 2006 Q1–2019 Q4; period used: 2006–2018
- Use: income, consumption expenditure and non-consumption expenditure of worker households with a head aged 39 or younger; saving rate = (income − consumption expenditure − non-consumption expenditure) / income, quarterly average

**hh_exp_2017_2018.xlsx**
- Provider: Ministry of Data and Statistics, Household Income and Expenditure Survey (expenditure part) (via KOSIS)
- Table: Monthly average household expenditure per household by age of household head (nationwide, one or more persons)
- Table ID: DT_1L9R108
- URL: https://kosis.kr/statHtml/statHtml.do?orgId=101&tblId=DT_1L9R108
- Downloaded: 10 November 2026
- Period: 2017–2018 (annual values of monthly averages)
- Use: in 2017–2018 the survey was split into income and expenditure parts, so consumption expenditure for these years is taken from this table

**hh_2019_2025.xlsx**
- Provider: Ministry of Data and Statistics, Household Income and Expenditure Survey (integrated survey from 2019) (via KOSIS)
- Table: Monthly average household income and expenditure per household by age of household head (nationwide, one or more persons)
- Table ID: DT_1L9U108
- URL: https://kosis.kr/statHtml/statHtml.do?orgId=101&tblId=DT_1L9U108
- Downloaded: 10 November 2026
- Period in file: 2019 Q1–2026 Q2; period used: 2019–2025
- Use: same as hh_2006_2018.xlsx

### 3. Age at first job and age at marriage

**grad_months.xlsx**
- Provider: Ministry of Data and Statistics, Economically Active Population Survey, Supplementary Survey of Youth (May of each year) (via KOSIS)
- Table: Time to college graduation by sex and type of program
- Table ID: DT_1DE9049S
- URL: https://kosis.kr/statHtml/statHtml.do?orgId=101&tblId=DT_1DE9049S
- Downloaded: 10 November 2026
- Period: 2010–2026
- Use: average time to graduation (months) of college graduates (including programs of three years or less) aged 15–29, by sex

**firstjob_months.xlsx**
- Provider: Ministry of Data and Statistics, Economically Active Population Survey, Supplementary Survey of Youth (May of each year) (via KOSIS)
- Table: Time to first job and average time to first job by sex (graduates or dropouts with work experience)
- Table ID: DT_1DE9058S
- URL: https://kosis.kr/statHtml/statHtml.do?orgId=101&tblId=DT_1DE9058S
- Downloaded: 10 November 2026
- Period: 2004–2026
- Use: average time to first job (months) of those aged 15–29, by sex
- Age at first job = 19 + time to graduation + time to first job

**marriage_age.xlsx**
- Provider: Ministry of Data and Statistics, Vital Statistics (via KOSIS)
- Table: Average age at first marriage by province and city/county/district
- Table ID: DT_1B83A09
- URL: https://kosis.kr/statHtml/statHtml.do?orgId=101&tblId=DT_1B83A09
- Downloaded: 10 November 2026
- Period: 2000–2025
- Use: average age at first marriage of husbands and wives in Seoul and the six metropolitan cities, by year of marriage

### 4. Interest rates and stock prices

**deposit_rate.csv**
- Provider: Bank of Korea, Economic Statistics System (ECOS), https://ecos.bok.or.kr
- Table: 1.3.3.1.1. Interest rates of deposit banks on deposits (new transactions)
- Period: January 2001–October 2026 (monthly; the October 2026 value is preliminary)
- Downloaded: 10 November 2026
- Contents: annual interest rates (%) on all time deposits and by maturity (less than 6 months, 6 months to less than 1 year, 1 to less than 2 years, 1 year, 2 to less than 3 years, 3 to less than 4 years, 4 to less than 5 years, 5 years or more)
- Use: time deposits with a maturity of 1 to less than 2 years (main analysis); all time deposits (robustness analysis)
- Encoding: UTF-8 with BOM

**kospi.xlsx**
- Source: Bank of Korea, Economic Statistics System (ECOS), Stock market (monthly, annual): KOSPI closing price, https://ecos.bok.or.kr/#/SearchStat; the KOSPI is compiled by Korea Exchange
- Original file: 주식시장월_년_08110040.xlsx (contents unchanged; only the file name was changed)
- Period: January 2001–October 2026 (monthly)
- Downloaded: 10 November 2026
- Contents: KOSPI month-end closing price (price index, dividends not included)
- Use: monthly return = month-on-month change in the closing price

**mortgage_rate.xlsx**
- Provider: Bank of Korea, Economic Statistics System (ECOS), weighted average interest rates of deposit banks on loans (new transactions); downloaded from the Bank of Korea Financial and Economic Snapshot (https://snapshot.bok.or.kr/dashboard/A4, "Household loan rates of deposit banks")
- Period: January 1996–October 2026 (monthly; mortgage rates from September 2001)
- Downloaded: 10 November 2026
- Contents: household loan, mortgage loan and general credit loan rates (% per year)
- Use: mortgage loan rate in December of the year of marriage, applied to the debt service ratio (DSR) and debt-to-income (DTI) limits of commercial bank mortgages

### 5. Apartment transactions

**apt/{region}/apt_{year}.csv** (35 files)
- Provider: Ministry of Land, Infrastructure and Transport (MOLIT), Real Estate Transaction Price Disclosure System, apartment sale transactions, https://rt.molit.go.kr
- Downloaded: 3 October 2026
- Period: contracts from January to December of each year, 2021–2025
- Columns: NO, 시 (city), 구 (district), 동 (legal neighborhood), 단지명 (complex name), 전용면적 (exclusive floor area, m²), 계약년 (contract year), 계약월 (contract month), 계약일 (contract day), 거래금액 (price, KRW 10,000), 층 (floor), 건축년도 (year built), 해제사유발생일 (date of cancellation; "-" if not cancelled)
- Encoding: CP949
- Use: transactions that were later cancelled (해제사유발생일 not "-") are excluded, and only apartments with 83–85 m² of exclusive floor area are used
- Note: Incheon transactions are recorded under the district names adopted in the July 2026 administrative reorganization (검단구, 서해구, 제물포구, 영종구). 검단구 and 서해구 correspond to the former Seo-gu, 제물포구 to the inland part of the former Jung-gu and the former Dong-gu, and 영종구 to the Yeongjong area of the former Jung-gu.

### 6. Supporting data not included

The share of time deposits with a maturity of 1 to less than 2 years (monthly average of 63.9% of the outstanding balance of time deposits at deposit banks in 2006–2025), reported in Section III.2 of the manuscript, was calculated from Bank of Korea ECOS, 1.2.1.1.6. Time deposits of deposit banks by maturity (end of period, KRW billion, January 2002–September 2026). This table is not used in the simulation and is not included in this repository.

## Glossary of Korean labels used by the code

The Korean labels in the code must stay in Korean because they match the labels in the original data files. The same glossary is given as comments in the notebook.

| Korean | English |
| --- | --- |
| 데이터 / 메타정보 | Data / Metadata (sheet names of KOSIS files) |
| 서울특별시, 부산광역시, 대구광역시, 인천광역시, 광주광역시, 대전광역시, 울산광역시 | Seoul, Busan, Daegu, Incheon, Gwangju, Daejeon, Ulsan |
| 전국 | Nationwide |
| 전문대졸 / 대졸이상 | Junior college graduates / University graduates or higher |
| 남 / 여, 남자 / 여자, 남편 / 아내 | Male / Female, Husband / Wife |
| 1년미만, 1~3년미만, 3~5년미만, 5~10년미만 | Experience: less than 1 year, 1–3, 3–5, 5–10 years |
| 월임금총액 (천원) | Total monthly wages (KRW thousand) |
| 근로자수 | Number of workers |
| 상용 월평균 임금 (원) | Average monthly wages of regular workers (KRW) |
| 39세이하가구 | Households with a head aged 39 or younger |
| 근로자가구 | Worker households |
| 소득 / 소비지출 / 비소비지출 | Income / Consumption expenditure / Non-consumption expenditure |
| 대졸자 | College graduates (including programs of three years or less) |
| 첫 취업 평균소요기간 | Average time to first job |
| 정기예금(1~2년 미만) | Time deposits, maturity of 1 to less than 2 years |
| 주택담보대출 | Mortgage loans |
| 거래금액 (만원) | Transaction price (KRW 10,000) |
| 해제사유발생일 | Date of cancellation |
| 투과 / 조정 | Speculation-overheated district / Adjustment target area (regulated areas in 2021) |
| 한도 | Loan cap |
| 디딤돌 소득요건 / 가격요건 | Didimdol loan income requirement / house price requirement not met |
| 예금 / 혼합 / 주식 | Deposit / Mixed / Stock strategy |
| 가능 / 불가 | Affordable / Unaffordable |

## How to run

The notebook was run in Google Colaboratory with Python 3.13.18, pandas 2.2.3 and NumPy 2.4.6.

1. Compress the contents of the `data/` folder into `data.zip` (with the files at the top level of the zip and the `apt/` folder inside it).
2. Upload `data.zip` to `MyDrive/research_data/data/` in Google Drive, or change the path `FOLDER` in the first cell of the notebook.
3. Open `simulation.ipynb` in Google Colaboratory and run all cells in order. The first cell mounts Google Drive and extracts the input data to `inputs/`.
4. Results are saved as CSV files in `out/`: `affordability_deposit.csv`, `affordability_mixed.csv` and `affordability_stock.csv` (results by asset management strategy), `binding_constraints.csv` (share of transactions by the constraint that determined borrowing capacity), `robustness.csv` (results under alternative assumptions, the stationary bootstrap and the Monte Carlo simulation) and `couple_income.csv` (couple's combined annual income). The stationary bootstrap and the Monte Carlo simulation each generate 10,000 paths.

## Terms of use

- **Code:** MIT License (see `LICENSE`).
- **Data:** The input data are public statistics and remain subject to the terms of use of each provider. Users of the data should cite the original providers.
  - **KOSIS (Ministry of Data and Statistics; Ministry of Employment and Labor):** KOSIS Terms of Use for Statistical Information (통계정보 활용약관), which require users to indicate the source.
  - **Bank of Korea ECOS (deposit rates, mortgage rates):** Bank of Korea Copyright Policy (저작권 보호방침), which requires users to indicate the Bank of Korea as the source and to indicate any modification of the information.
  - **MOLIT Real Estate Transaction Price Disclosure System (apartment transactions):** The data were downloaded manually from the system. Its notice prohibits accessing the content or collecting, processing, changing or redistributing it by automated means such as scraping or crawlers. The same data are also available through the MOLIT open API on the Public Data Portal (https://www.data.go.kr).
  - **KOSPI:** The KOSPI month-end closing prices were obtained from Bank of Korea ECOS and are included for academic reproducibility. The KOSPI is compiled by Korea Exchange; users should cite Bank of Korea ECOS and Korea Exchange as the sources.

## Citation

If you use this code or data, please cite the article above and the archived version of this repository: Lee, S., & Kim, T. (2026). *Simulation code and input data for "Can Newlyweds in Korea Buy an Apartment with a Mortgage?"* (Version v1.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25064585
