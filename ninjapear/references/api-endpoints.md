# NinjaPear API Endpoints Reference

Base URL: `https://nubela.co`
Auth: `Authorization: Bearer YOUR_API_KEY`

**Note on `website` / `employer_website` parameters:** Every endpoint that takes one of these parameters (everything except `GET /company/logo`) accepts either a URL/domain (e.g., `https://stripe.com`) or a free-form company name (e.g., `Stripe`). Names are resolved server-side at no extra credit cost. URL is preferred for precision; for ambiguous names, call `GET /company/website` first with `country_code`/`hint` to disambiguate.

---

## Company Logo

`GET /api/v1/company/logo` | **FREE**

**Note:** Unlike other endpoints, `website` here must be a URL or domain -- company names are not accepted (no inline name resolution).

**Parameters:**

| Name | Required | Type | Description |
|------|----------|------|-------------|
| `website` | Yes | string | Company website URL or domain (URL/domain only -- no company names) |

**Response:** Raw PNG image (128x128), Content-Type: `image/png`

**Errors:** 404 (no logo found, not charged)

---

## Company Details

`GET /api/v1/company/details` | **3-6 credits**

Cost: 3 base + 2 if `include_employee_count=true` + 1 if `follower_count=include`

**Parameters:**

| Name | Required | Type | Default | Description |
|------|----------|------|---------|-------------|
| `website` | Yes | string | - | Company website URL or company name |
| `include_employee_count` | No | bool | false | Fetch employee count via web search (+2 cr) |
| `follower_count` | No | string | - | Pass `"include"` for X/Twitter follower counts (+1 cr) |

**Response:**

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Company name |
| `description` | string | Company description |
| `tagline` | string? | Company tagline |
| `industry` | integer | GICS 8-digit industry code |
| `company_type` | string | `PUBLIC_COMPANY`, `PRIVATELY_HELD`, `GOVERNMENT_AGENCY`, `NON_PROFIT`, `EDUCATIONAL`, `PARTNERSHIP`, `SELF_EMPLOYED`, `SELF_OWNED` |
| `founded_year` | integer | Year founded |
| `specialties` | string[] | Company specialties |
| `websites` | string[] | All company website URLs |
| `logo_url` | string | URL to logo endpoint |
| `cover_pic_url` | string? | Cover image URL |
| `facebook_url` | string? | Facebook profile URL |
| `twitter_url` | string? | X/Twitter profile URL |
| `instagram_url` | string? | Instagram profile URL |
| `employee_count` | integer? | Estimated employee count |
| `employee_count_range_min` | integer? | Min range (only with `include_employee_count=true`) |
| `employee_count_range_max` | integer? | Max range (only with `include_employee_count=true`) |
| `follower_count` | integer? | X followers (only with `follower_count=include`) |
| `following_count` | integer? | X following (only with `follower_count=include`) |
| `addresses` | Address[] | Office locations |
| `executives` | Executive[] | Company executives |
| `similar_companies` | string | URL to competitor listing endpoint |
| `updates` | string | URL to company updates endpoint |
| `funding` | string | URL to company funding endpoint |
| `public_listing` | PublicListing? | Stock info (null for private companies) |

**Address:**

| Field | Type | Description |
|-------|------|-------------|
| `address_type` | string | `HEADQUARTERS`, `REGISTERED`, `BRANCH`, `MAILING`, `OTHER` |
| `line1` | string | Street address |
| `line2` | string? | Address line 2 |
| `city` | string | City |
| `state` | string | State/province |
| `postal_code` | string | Postal/ZIP code |
| `country_code` | string | ISO 3166-1 alpha-2 |
| `country` | string | Full country name |
| `is_primary` | bool | Primary address flag |

**Executive:**

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Full name |
| `title` | string | Job title |
| `role` | string | `CEO`, `CFO`, `COO`, `CTO`, `CMO`, `PRESIDENT`, `VICE_PRESIDENT`, `DIRECTOR`, `BOARD_MEMBER`, `CHAIRMAN`, `FOUNDER`, `OTHER` |

**PublicListing (non-null for public companies only):**

| Field | Type | Description |
|-------|------|-------------|
| `stock_symbol` | string | Ticker symbol |
| `ipo_date` | string | IPO date (ISO) |
| `isin` | string | ISIN |
| `figi` | string | FIGI |
| `cusip` | string | CUSIP |
| `lei` | string | LEI |
| `cik` | string | SEC CIK |
| `sic_code` | string | SIC code |
| `revenue_usd` | integer? | Annual revenue USD |
| `revenue_captured_at` | string | Revenue capture date |
| `ebitda_usd` | integer? | EBITDA USD |
| `ebitda_captured_at` | string | EBITDA capture date |

**Errors:** 400 (website unreachable, not charged), 404 (not found, **charged 3 cr**)

---

## Employee Count

`GET /api/v1/company/employee-count` | **2 credits**

**Parameters:**

| Name | Required | Type | Description |
|------|----------|------|-------------|
| `website` | Yes | string | Company website URL or company name |

**Response:**

| Field | Type | Description |
|-------|------|-------------|
| `employee_count` | integer | Estimated employee count |

**Errors:** 404 (not found, not charged)

---

## Company Updates

`GET /api/v1/company/updates` | **2 credits**

**Parameters:**

| Name | Required | Type | Description |
|------|----------|------|-------------|
| `website` | Yes | string | Company website URL or company name |

**Response:**

| Field | Type | Description |
|-------|------|-------------|
| `blogs` | string[] | Blog RSS feed or page URLs |
| `x_profile` | string? | X/Twitter profile URL |
| `updates` | Update[] | Updates sorted by timestamp desc |
| `timestamp` | string | UTC timestamp of data pull (ISO 8601) |

**Update:**

| Field | Type | Description |
|-------|------|-------------|
| `url` | string | URL of blog post or tweet |
| `title` | string | Title (first 80 chars for tweets) |
| `description` | string | Description/text (up to 500 chars) |
| `image_url` | string? | Image URL |
| `timestamp` | string? | Publication timestamp (ISO 8601) |
| `source` | string | `blog` or `x` |

**Errors:** 400 (missing/invalid website, not charged)

---

## Company Funding

`GET /api/v1/company/funding` | **2 credits + 1/investor**

Base cost charged even on 404.

**Parameters:**

| Name | Required | Type | Description |
|------|----------|------|-------------|
| `website` | Yes | string | Company website URL or company name |

**Response:**

| Field | Type | Description |
|-------|------|-------------|
| `total_funds_raised_usd` | integer? | Total funding USD (null if undisclosed) |
| `funding_rounds` | FundingRound[] | Rounds sorted by date desc |

**FundingRound:**

| Field | Type | Description |
|-------|------|-------------|
| `round_type` | string | `PRE_SEED`, `SEED`, `SERIES_A`-`SERIES_Z`, `BRIDGE`, `VENTURE_DEBT`, `CONVERTIBLE_NOTE`, `GRANT`, `SECONDARY_SALE`, `PRIVATE_EQUITY`, `GROWTH_EQUITY`, `IPO`, `POST_IPO_EQUITY`, `POST_IPO_DEBT`, `DEBT_FINANCING`, `CROWDFUNDING`, `CORPORATE_ROUND`, `UNKNOWN` |
| `date` | string? | Round date (YYYY-MM-DD) |
| `amount_usd` | integer? | Amount raised USD |
| `investors` | Investor[] | Round investors |

**Investor:**

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Investor name |
| `website` | string? | Investor website domain |
| `type` | string | `company` (VC/PE/corporate) or `angel` (individual) |
| `amount_usd` | integer? | Contribution USD |

**Errors:** 400 (invalid website, not charged), 404 (not found, **charged 2 cr**)

---

## Company Website Lookup

`GET /api/v1/company/website` | **1 credit**

Resolve a free-form company name to its canonical website URL. Cached results are served instantly. Charged on both 200 (matched) and 404 (no match).

**Parameters:**

| Name | Required | Type | Description |
|------|----------|------|-------------|
| `company_name` | Yes | string | Company name to resolve (e.g. `Stripe`) |
| `country_code` | No | string | ISO 3166-1 alpha-2 country code (e.g. `us`, `gb`) to disambiguate same-named companies |
| `hint` | No | string | Free-form hint (e.g. `payments`, `cloud storage`) to disambiguate by industry/keywords |

**Response (200):**

| Field | Type | Description |
|-------|------|-------------|
| `website` | string | Canonical website URL (e.g. `https://stripe.com`) |

**Errors:**
- 400 (missing `company_name` or invalid `country_code`, not charged)
- 404 (no website match found, **charged 1 cr**) -- response: `{"error": "No website match could be found for the given company name"}`

---

## Customer Listing

`GET /api/v1/customer/listing` | **1 credit + 2/company returned**

Charged even for empty results.

**Parameters:**

| Name | Required | Type | Default | Description |
|------|----------|------|---------|-------------|
| `website` | Yes | string | - | Company website URL or company name |
| `cursor` | No | string | null | Pagination cursor from `next_page` |
| `page_size` | No | integer | 200 | Results per page (1-200) |
| `quality_filter` | No | bool | true | Filter junk TLDs and unreachable sites |

**Response:**

| Field | Type | Description |
|-------|------|-------------|
| `customers` | CustomerCompany[] | Companies that pay for the target's product |
| `investors` | CustomerCompany[] | VC firms, PE funds, angel networks |
| `partner_platforms` | CustomerCompany[] | Partners, integrations, tech stack |
| `next_page` | string? | Pagination URL (null if last page) |

**CustomerCompany:**

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Company name |
| `description` | string | Brief description |
| `tagline` | string? | Tagline |
| `website` | string | Website URL |
| `company_logo_url` | string? | URL to logo endpoint |
| `id` | string | Unique ID |
| `industry` | integer | GICS 8-digit code |
| `specialties` | string[] | Specialties |
| `x_profile` | string? | X/Twitter URL |

**Errors:** 400 (insufficient info about target, not charged)

**Response Headers:** `X-NinjaPear-Credit-Cost` (total credits charged)

---

## Competitor Listing

`GET /api/v1/competitor/listing` | **2 credits/competitor (min 5 credits)**

Minimum 5 credits charged even if no results found.

**Parameters:**

| Name | Required | Type | Description |
|------|----------|------|-------------|
| `website` | Yes | string | Company website URL or company name |

**Response:**

| Field | Type | Description |
|-------|------|-------------|
| `competitors` | CompetitorCompany[] | Competitor companies |

**CompetitorCompany:**

| Field | Type | Description |
|-------|------|-------------|
| `company_details_url` | string | URL to company details endpoint |
| `website` | string | Competitor website URL |
| `competition_reason` | string | `product_overlap` or `organic_keyword_overlap` |

**Errors:** 400 (insufficient info, not charged)

---

## Person Profile

`GET /api/v1/employee/profile` | **3 credits**

Charged even on 404.

**Parameters (at least one valid combination required):**

| Name | Required | Type | Description |
|------|----------|------|-------------|
| `work_email` | Conditional | string | Work email (e.g. `john@stripe.com`) |
| `first_name` | Conditional | string | First name (with `employer_website`) |
| `middle_name` | No | string | Middle name (improves accuracy) |
| `last_name` | No | string | Last name (improves accuracy) |
| `employer_website` | Conditional | string | Employer website URL or company name |
| `role` | No | string | Job title (with `employer_website`) |

**Valid combinations:** `work_email` alone, `first_name` + `employer_website`, `employer_website` + `role`

**Response:**

| Field | Type | Description |
|-------|------|-------------|
| `first_name` | string | First name |
| `middle_name` | string? | Middle name |
| `last_name` | string | Last name |
| `full_name` | string | Full name |
| `profile_pic_url` | string? | Profile picture URL |
| `bio` | string? | X/Twitter bio |
| `follower_count` | integer? | X followers |
| `following_count` | integer? | X following |
| `country` | string? | ISO 3166-1 alpha-2 |
| `city` | string? | UN/LOCODE |
| `state` | string? | ISO 3166-2 subdivision |
| `x_handle` | string? | X handle (no @) |
| `x_profile_url` | string? | X profile URL |
| `personal_website` | string? | Personal website |
| `work_experience` | WorkExperience[] | Jobs (most recent first) |
| `education` | Education[] | Education (most recent first) |
| `similar_people` | string | URL to similar people endpoint |

**WorkExperience:**

| Field | Type | Description |
|-------|------|-------------|
| `role` | string | Job title |
| `company_name` | string | Company name |
| `company_website` | string? | Company website |
| `description` | string? | Role description |
| `start_date` | string? | Start (YYYY-MM) |
| `end_date` | string? | End (YYYY-MM), null = current |

**Education:**

| Field | Type | Description |
|-------|------|-------------|
| `major` | string | Degree and field |
| `school` | string | School name |
| `start_date` | string? | Start (YYYY-MM) |
| `end_date` | string? | End (YYYY-MM) |

**Errors:** 400 (invalid input, not charged), 404 (not found, **charged 3 cr**), 503 (service unavailable, not charged)

---

## Work Email

`GET /api/v1/employee/work-email` | **2 credits on hit, 0.5 credit on miss**

Find a person's work email given first name + employer domain. The 0.5 cr miss charge is a token anti-abuse fee when no email can be found or inferred.

**Parameters:**

| Name | Required | Type | Description |
|------|----------|------|-------------|
| `first_name` | Yes | string | Person's first name |
| `domain` | Yes | string | Employer domain (e.g. `stripe.com`) |
| `last_name` | No | string | Last name -- improves accuracy of pattern inference |
| `_force_refresh` | No | bool | Bypass cache and re-resolve (default false) |

**Response (200):**

| Field | Type | Description |
|-------|------|-------------|
| `work_email` | string \| null | Best-effort work email. `null` if no public email was found AND no pattern could be inferred from the domain |

**Errors:**
- 400 (missing `first_name` or `domain`, not charged)
- 503 (service temporarily unavailable, not charged) -- retry later
- Note: 200 with `work_email: null` charges 0.5 cr (the miss-charge); 200 with a real email charges 2 cr

---

## Similar People

`GET /api/v1/employee/similar` | **10 credits + 5/company searched**

Long-running streaming endpoint: 1-3 min average, up to 5 min. Set HTTP timeout to 300s. Cached results are **FREE** (repeat queries by same user cost 0).

**Parameters:** Same as Person Profile endpoint.

**Response:**

| Field | Type | Description |
|-------|------|-------------|
| `target` | PersonProfile | Target person's full profile |
| `attempted_searches` | AttemptedSearch[] | Companies/roles searched |
| `similar_people` | PersonProfile[] | Similar people found |
| `credit_cost` | integer | Credits charged (0 for cached) |

**AttemptedSearch:**

| Field | Type | Description |
|-------|------|-------------|
| `employer_website` | string | Competitor domain searched |
| `role` | string | Role searched |

**Errors:** 400 (invalid input), 403 (need min 10 credits), 404 (target not resolved), 503 (unavailable)

---

## Disposable Email Checker

`GET /api/v1/contact/disposable-email` | **FREE**

**Parameters:**

| Name | Required | Type | Description |
|------|----------|------|-------------|
| `email` | Yes | string | Email address to check |

**Response:**

| Field | Type | Description |
|-------|------|-------------|
| `email` | string | Email checked |
| `is_disposable_email` | bool | Whether disposable/temporary |
| `is_free_email` | bool | Whether free provider (Gmail, Yahoo, etc.) |

**Errors:** 400 (invalid email format)

---

## Credit Balance

`GET /api/v1/meta/credit-balance` | **FREE**

**Parameters:** None

**Response:**

| Field | Type | Description |
|-------|------|-------------|
| `credit_balance` | integer | Current credit balance |

**Errors:** 401 (invalid API key)
