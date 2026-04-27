# NinjaPear SDK Usage Examples

Complete working examples for every endpoint in Python and JavaScript.

---

## Client Setup

### Python

```python
import os
import ninjapear

config = ninjapear.Configuration(
    host="https://nubela.co",
    access_token=os.environ["NINJAPEAR_API_KEY"]
)
api_client = ninjapear.ApiClient(config)

# Create API instances (reuse across calls)
company_api = ninjapear.CompanyAPIApi(api_client)
customer_api = ninjapear.CustomerAPIApi(api_client)
competitor_api = ninjapear.CompetitorAPIApi(api_client)
employee_api = ninjapear.EmployeeAPIApi(api_client)
contact_api = ninjapear.ContactAPIApi(api_client)
monitor_api = ninjapear.MonitorAPIApi(api_client)
meta_api = ninjapear.MetaAPIApi(api_client)
```

### JavaScript

```javascript
const NinjaPear = require("ninjapear");

const client = new NinjaPear.ApiClient();
client.authentications["bearerAuth"].accessToken = process.env.NINJAPEAR_API_KEY;

const companyApi = new NinjaPear.CompanyAPIApi(client);
const customerApi = new NinjaPear.CustomerAPIApi(client);
const competitorApi = new NinjaPear.CompetitorAPIApi(client);
const employeeApi = new NinjaPear.EmployeeAPIApi(client);
const contactApi = new NinjaPear.ContactAPIApi(client);
const monitorApi = new NinjaPear.MonitorAPIApi(client);
const metaApi = new NinjaPear.MetaAPIApi(client);
```

---

## Company Details

### Python

```python
# Cost: 3 credits (base)
details = company_api.get_company_details(website="https://stripe.com")
print(details.name, details.industry, details.description)
print(details.executives)  # List of Executive objects
print(details.addresses)   # List of Address objects

# A company name also works (resolved server-side at no extra cost):
details = company_api.get_company_details(website="Stripe")

# With employee count (+2 credits) and follower count (+1 credit)
details = company_api.get_company_details(
    website="https://stripe.com",
    include_employee_count=True,
    follower_count="include"
)
print(details.employee_count, details.follower_count)
```

### JavaScript

```javascript
// Cost: 3 credits (base)
companyApi.getCompanyDetails("https://stripe.com", {}, (err, data) => {
  console.log(data.name, data.industry, data.description);
  console.log(data.executives);
  console.log(data.addresses);
});

// A company name also works (resolved server-side at no extra cost):
companyApi.getCompanyDetails("Stripe", {}, (err, data) => {
  console.log(data.name);
});

// With options
companyApi.getCompanyDetails("https://stripe.com", {
  includeEmployeeCount: true,
  followerCount: "include"
}, (err, data) => {
  console.log(data.employeeCount, data.followerCount);
});
```

---

## Employee Count

### Python

```python
# Cost: 2 credits
result = company_api.get_employee_count(website="https://stripe.com")
print(result.employee_count)
```

### JavaScript

```javascript
// Cost: 2 credits
companyApi.getEmployeeCount("https://stripe.com", (err, data) => {
  console.log(data.employeeCount);
});
```

---

## Company Updates

### Python

```python
# Cost: 2 credits
updates = company_api.get_company_updates(website="https://stripe.com")
for update in updates.updates:
    print(f"[{update.source}] {update.title} - {update.url}")
    print(f"  {update.description}")
```

### JavaScript

```javascript
// Cost: 2 credits
companyApi.getCompanyUpdates("https://stripe.com", (err, data) => {
  data.updates.forEach(update => {
    console.log(`[${update.source}] ${update.title} - ${update.url}`);
  });
});
```

---

## Company Funding

### Python

```python
# Cost: 2 credits + 1 per unique investor
funding = company_api.get_company_funding(website="https://stripe.com")
print(f"Total raised: ${funding.total_funds_raised_usd}")
for round in funding.funding_rounds:
    print(f"{round.round_type}: ${round.amount_usd} on {round.date}")
    for investor in round.investors:
        print(f"  - {investor.name} ({investor.type}): ${investor.amount_usd}")
```

### JavaScript

```javascript
// Cost: 2 credits + 1 per unique investor
companyApi.getCompanyFunding("https://stripe.com", (err, data) => {
  console.log(`Total raised: $${data.totalFundsRaisedUsd}`);
  data.fundingRounds.forEach(round => {
    console.log(`${round.roundType}: $${round.amountUsd} on ${round.date}`);
    round.investors.forEach(inv => {
      console.log(`  - ${inv.name} (${inv.type})`);
    });
  });
});
```

---

## Company Logo

### Python

```python
# Cost: FREE
# Returns raw PNG bytes
logo_bytes = company_api.get_company_logo(website="https://stripe.com")
with open("stripe_logo.png", "wb") as f:
    f.write(logo_bytes)

# Or just use the URL directly in your app:
# https://nubela.co/api/v1/company/logo?website=https%3A%2F%2Fstripe.com
```

### JavaScript

```javascript
// Cost: FREE
companyApi.getCompanyLogo("https://stripe.com", (err, data) => {
  require("fs").writeFileSync("stripe_logo.png", Buffer.from(data));
});

// Or use the URL directly:
// https://nubela.co/api/v1/company/logo?website=https%3A%2F%2Fstripe.com
```

---

## Company Website Lookup

### Python

```python
# Cost: 1 credit (charged on both match and 404 no-match)
result = company_api.get_company_website(company_name="Stripe")
print(result.website)  # "https://stripe.com"

# Disambiguate same-named companies by country
result = company_api.get_company_website(company_name="Acme", country_code="us")

# Disambiguate by industry/keyword hint
result = company_api.get_company_website(company_name="Acme", hint="cloud storage")
```

### JavaScript

```javascript
// Cost: 1 credit (charged on both match and 404 no-match)
companyApi.getCompanyWebsite("Stripe", {}, (err, data) => {
  console.log(data.website);  // "https://stripe.com"
});

// Disambiguate same-named companies
companyApi.getCompanyWebsite("Acme", { countryCode: "us" }, (err, data) => {
  console.log(data.website);
});

companyApi.getCompanyWebsite("Acme", { hint: "cloud storage" }, (err, data) => {
  console.log(data.website);
});
```

---

## Competitor Listing

### Python

```python
# Cost: 2 credits per competitor (min 5 credits)
response = competitor_api.get_competitor_listing(website="https://stripe.com")
for competitor in response.competitors:
    print(f"{competitor.website} - reason: {competitor.competition_reason}")
```

### JavaScript

```javascript
// Cost: 2 credits per competitor (min 5 credits)
competitorApi.getCompetitorListing("https://stripe.com", (err, data) => {
  data.competitors.forEach(c => {
    console.log(`${c.website} - reason: ${c.competitionReason}`);
  });
});
```

---

## Customer Listing

### Python

```python
# Cost: 1 credit + 2 per company returned
response = customer_api.get_customer_listing(website="https://stripe.com")

for customer in response.customers:
    print(f"Customer: {customer.name} - {customer.website}")

for investor in response.investors:
    print(f"Investor: {investor.name} - {investor.website}")

for partner in response.partner_platforms:
    print(f"Partner: {partner.name} - {partner.website}")
```

### Python (with pagination)

```python
from urllib.parse import urlparse, parse_qs

all_customers = []
cursor = None

while True:
    response = customer_api.get_customer_listing(
        website="https://stripe.com",
        page_size=50,
        cursor=cursor
    )
    all_customers.extend(response.customers or [])

    if not response.next_page:
        break

    cursor = parse_qs(urlparse(response.next_page).query).get("cursor", [None])[0]
```

### JavaScript

```javascript
// Cost: 1 credit + 2 per company returned
customerApi.getCustomerListing("https://stripe.com", {}, (err, data) => {
  data.customers.forEach(c => console.log(`Customer: ${c.name}`));
  data.investors.forEach(i => console.log(`Investor: ${i.name}`));
  data.partnerPlatforms.forEach(p => console.log(`Partner: ${p.name}`));
});
```

---

## Person Profile

### Python

```python
# Cost: 3 credits
# By work email
profile = employee_api.get_person_profile(work_email="john@stripe.com")

# By name + employer
profile = employee_api.get_person_profile(
    first_name="John",
    last_name="Collison",
    employer_website="https://stripe.com"
)

# By role + employer
profile = employee_api.get_person_profile(
    role="CEO",
    employer_website="https://stripe.com"
)

print(profile.full_name, profile.bio)
for job in profile.work_experience:
    current = "(current)" if job.end_date is None else ""
    print(f"  {job.role} at {job.company_name} {current}")
```

### JavaScript

```javascript
// Cost: 3 credits
employeeApi.getPersonProfile({
  workEmail: "john@stripe.com"
}, (err, data) => {
  console.log(data.fullName, data.bio);
  data.workExperience.forEach(job => {
    console.log(`  ${job.role} at ${job.companyName}`);
  });
});
```

---

## Work Email

### Python

```python
# Cost: 2 credits on hit, 0.5 credit on miss (anti-abuse token charge)
result = employee_api.get_work_email(first_name="Patrick", domain="stripe.com")
if result.work_email:
    print(f"Found: {result.work_email}")  # e.g. "patrick@stripe.com"
else:
    # 0.5 cr charged when no email found AND no pattern could be inferred
    print("No work email found")

# Add last_name to improve accuracy of pattern inference
result = employee_api.get_work_email(
    first_name="Patrick",
    last_name="Collison",
    domain="stripe.com"
)
```

### JavaScript

```javascript
// Cost: 2 credits on hit, 0.5 credit on miss
employeeApi.getWorkEmail("Patrick", "stripe.com", {}, (err, data) => {
  if (data.workEmail) {
    console.log(`Found: ${data.workEmail}`);
  } else {
    // 0.5 cr charged when no email found
    console.log("No work email found");
  }
});

// With last_name for better accuracy
employeeApi.getWorkEmail("Patrick", "stripe.com", {
  lastName: "Collison"
}, (err, data) => {
  console.log(data.workEmail);
});
```

---

## Disposable Email Check

### Python

```python
# Cost: FREE
result = contact_api.check_disposable_email(email="user@tempmail.com")
print(result.is_disposable_email)  # True
print(result.is_free_email)        # True/False
```

### JavaScript

```javascript
// Cost: FREE
contactApi.checkDisposableEmail("user@tempmail.com", (err, data) => {
  console.log(data.isDisposableEmail);
  console.log(data.isFreeEmail);
});
```

---

## Credit Balance

### Python

```python
# Cost: FREE
balance = meta_api.get_credit_balance()
print(f"Credits remaining: {balance.credit_balance}")
```

### JavaScript

```javascript
// Cost: FREE
metaApi.getCreditBalance((err, data) => {
  console.log(`Credits remaining: ${data.creditBalance}`);
});
```

---

## Monitor API: Create Feed with Targets

### Python

```python
# Cost: 3 credits (one-time feed creation)
from ninjapear.models import CreateFeedRequest, CreateFeedRequestTargetsInner

feed = monitor_api.create_feed(CreateFeedRequest(
    name="Competitor Watch",
    is_public=False,
    email_notifications="on_updates",
    targets=[
        CreateFeedRequestTargetsInner(
            website_url="https://stripe.com",
            settings={"monitor_blog": True, "monitor_x": True, "monitor_website": True, "frequency_days": 7}
        ),
        CreateFeedRequestTargetsInner(
            website_url="https://square.com",
            settings={"monitor_blog": True, "monitor_x": False, "monitor_website": True, "frequency_days": 14}
        ),
    ]
))
print(f"Feed created: {feed.id}")
print(f"RSS URL: {feed.rss_url}")
```

### JavaScript

```javascript
// Cost: 3 credits (one-time)
monitorApi.createFeed({
  name: "Competitor Watch",
  isPublic: false,
  emailNotifications: "on_updates",
  targets: [
    {
      websiteUrl: "https://stripe.com",
      settings: { monitorBlog: true, monitorX: true, monitorWebsite: true, frequencyDays: 7 }
    },
    {
      websiteUrl: "https://square.com",
      settings: { monitorBlog: true, monitorX: false, monitorWebsite: true, frequencyDays: 14 }
    }
  ]
}, (err, data) => {
  console.log(`Feed created: ${data.id}`);
  console.log(`RSS URL: ${data.rssUrl}`);
});
```

---

## Monitor API: Manage Feeds and Targets

### Python

```python
# List all feeds (FREE)
feeds = monitor_api.list_feeds()
for f in feeds.feeds:
    print(f"{f.name} ({f.target_count} targets) - suspended: {f.is_suspended}")

# Get feed details (FREE)
feed = monitor_api.get_feed(feed_id="feed_abc123")

# Add a target to existing feed (FREE)
from ninjapear.models import AddTargetRequest
target = monitor_api.add_target(
    feed_id="feed_abc123",
    add_target_request=AddTargetRequest(
        website_url="https://shopify.com",
        settings={"monitor_blog": True, "monitor_x": True, "frequency_days": 7}
    )
)

# Update target settings (FREE)
from ninjapear.models import UpdateTargetRequest
monitor_api.update_target(
    feed_id="feed_abc123",
    target_id="target_xyz",
    update_target_request=UpdateTargetRequest(
        settings={"frequency_days": 3}
    )
)

# Remove target (FREE)
monitor_api.delete_target(feed_id="feed_abc123", target_id="target_xyz")

# Delete feed (FREE)
monitor_api.delete_feed(feed_id="feed_abc123")
```

---

## Concurrent Requests (Multiple Companies)

### Python

```python
import asyncio
import os
import ninjapear

config = ninjapear.Configuration(
    host="https://nubela.co",
    access_token=os.environ["NINJAPEAR_API_KEY"]
)

companies = ["https://stripe.com", "https://shopify.com", "https://square.com"]

async def fetch_details(website):
    with ninjapear.ApiClient(config) as client:
        api = ninjapear.CompanyAPIApi(client)
        return api.get_company_details(website=website)

async def main():
    results = await asyncio.gather(*[fetch_details(url) for url in companies])
    for result in results:
        print(f"{result.name}: {result.industry}")

asyncio.run(main())
```

### JavaScript

```javascript
const companies = ["https://stripe.com", "https://shopify.com", "https://square.com"];

Promise.all(
  companies.map(website =>
    new Promise((resolve, reject) => {
      companyApi.getCompanyDetails(website, {}, (err, data) => {
        if (err) reject(err);
        else resolve(data);
      });
    })
  )
).then(results => {
  results.forEach(r => console.log(`${r.name}: ${r.industry}`));
});
```
