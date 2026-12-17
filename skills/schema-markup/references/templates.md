# JSON-LD templates

Replace every value in angle brackets. Delete properties you cannot fill truthfully.

## Sitewide graph (home page)
```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://<domain>/#organization",
      "name": "<Brand>",
      "url": "https://<domain>/",
      "logo": "https://<domain>/<logo>.png",
      "sameAs": ["<profile url>", "<profile url>"],
      "contactPoint": {"@type": "ContactPoint", "contactType": "customer service", "telephone": "<+1 555 0100>"}
    },
    {
      "@type": "WebSite",
      "@id": "https://<domain>/#website",
      "url": "https://<domain>/",
      "name": "<Brand>",
      "publisher": {"@id": "https://<domain>/#organization"}
    }
  ]
}
```

## Article with author and breadcrumbs
```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "BlogPosting",
      "@id": "https://<domain>/<path>/#article",
      "headline": "<Title, 110 characters or fewer>",
      "image": "https://<domain>/<image>.jpg",
      "datePublished": "<2026-01-15>",
      "dateModified": "<2026-02-01>",
      "author": {"@id": "https://<domain>/about/<author>/#person"},
      "publisher": {"@id": "https://<domain>/#organization"},
      "isPartOf": {"@id": "https://<domain>/#website"},
      "mainEntityOfPage": "https://<domain>/<path>/"
    },
    {
      "@type": "Person",
      "@id": "https://<domain>/about/<author>/#person",
      "name": "<Author Name>",
      "url": "https://<domain>/about/<author>/",
      "sameAs": ["<profile url>"]
    },
    {
      "@type": "BreadcrumbList",
      "itemListElement": [
        {"@type": "ListItem", "position": 1, "name": "Home", "item": "https://<domain>/"},
        {"@type": "ListItem", "position": 2, "name": "<Section>", "item": "https://<domain>/<section>/"},
        {"@type": "ListItem", "position": 3, "name": "<Title>"}
      ]
    }
  ]
}
```

## Product with offer
```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "@id": "https://<domain>/<product>/#product",
  "name": "<Product>",
  "image": ["https://<domain>/<image>.jpg"],
  "sku": "<SKU>",
  "brand": {"@type": "Brand", "name": "<Brand>"},
  "offers": {
    "@type": "Offer",
    "url": "https://<domain>/<product>/",
    "price": "<49.00>",
    "priceCurrency": "<USD>",
    "availability": "https://schema.org/InStock",
    "shippingDetails": {"@type": "OfferShippingDetails", "shippingRate": {"@type": "MonetaryAmount", "value": "<0>", "currency": "<USD>"}},
    "hasMerchantReturnPolicy": {"@type": "MerchantReturnPolicy", "applicableCountry": "<US>", "returnPolicyCategory": "https://schema.org/MerchantReturnFiniteReturnWindow", "merchantReturnDays": 30}
  }
}
```
Add `aggregateRating` only from real reviews shown on the page.

## Local business
```json
{
  "@context": "https://schema.org",
  "@type": "<Plumber>",
  "@id": "https://<domain>/<location>/#business",
  "name": "<Exact business name>",
  "url": "https://<domain>/<location>/",
  "telephone": "<same phone as the profile>",
  "address": {"@type": "PostalAddress", "streetAddress": "<street>", "addressLocality": "<city>", "addressRegion": "<region>", "postalCode": "<code>", "addressCountry": "<US>"},
  "geo": {"@type": "GeoCoordinates", "latitude": "<0.0000>", "longitude": "<0.0000>"},
  "openingHoursSpecification": [{"@type": "OpeningHoursSpecification", "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday"], "opens": "08:00", "closes": "18:00"}],
  "areaServed": ["<town>", "<town>"],
  "sameAs": ["<business profile url>"],
  "parentOrganization": {"@id": "https://<domain>/#organization"}
}
```
Use the most specific type that fits (Dentist, Plumber, Restaurant, Attorney). Fall back to LocalBusiness only when none fit. A service area business leaves out the street address and lists areaServed.
