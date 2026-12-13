
# Airbnb Market Intelligence – Week 1

**Fathima Nasha K C**  
**Programme:** AnalystLab Africa Experience Lab  
**Track:** Data Analytics

## 1. Project Overview

This project analyses Airbnb listings across 10 cities to understand listing distribution, host performance, advertised pricing and historical review activity.

Tools Used:
- MySQL
- Power BI
- Power Query
- DAX

## 2. Data Quality Assessment

| Issue | Impact | Handling |
|---|---|---|
| Review rows equal 1,048,575 | Review data is likely truncated | Review results reported as partial |
| Review city chart shows Paris only | Reviews cannot be compared across cities | Stated as a limitation |
| review_date imported as 0000-00-00 | No time analysis possible | Review data reloaded |
| Many NA values in host_response_time | Response time unknown for many hosts | Kept as NA, not treated as zero |
| Unknown and blank host_identity_verified values | Category meaning is unclear | Shown as recorded |
| Prices in different local currencies | Cities cannot be compared directly | Compared within each city or currency |
| Latest review years are incomplete | Recent decline may be misleading | Not interpreted as a fall in demand |

## 3. KPI Definition Sheet

| KPI | Definition | Value |
|---|---|---:|
| Total Listings | Count of listings | 280K |
| Total Cities | Distinct cities | 10 |
| Total Hosts | Distinct host_id | 182K |
| Avg Listings per Host | Total Listings / Total Hosts | 1.54 |
| Avg Response Rate | Average host_response_rate, blanks excluded | 87.74% |
| Avg Acceptance Rate | Average host_accept
