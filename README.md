# modeller
# E-Commerce Clickstream Data Modeling: Phase 1 → Phase 5

> Domain-specific data modeling for e-commerce clickstream analytics — from raw shopper interactions to purchase prediction, basket analysis, and personalized recommendations.

---

## E-Commerce Event Taxonomy

Before modeling, these are the **domain-specific events** that enrich every phase:

```mermaid
mindmap
  root((E-Commerce\nClickstream Events))
    🛍️ Discovery
      page_view::homepage
      page_view::category
      page_view::search_results
      search_query
      filter_applied
      sort_changed
      banner_impression
      banner_click
    📦 Product Engagement
      page_view::pdp
      product_image_zoom
      product_image_swipe
      size_guide_open
      review_scroll
      review_click
      wishlist_add
      wishlist_remove
      compare_add
      stock_alert_subscribe
    🛒 Cart & Checkout
      add_to_cart
      remove_from_cart
      cart_view
      quantity_change
      coupon_applied
      coupon_failed
      checkout_start
      checkout_step_address
      checkout_step_payment
      checkout_step_review
      order_placed
    💳 Post-Purchase
      order_confirmation_view
      tracking_page_view
      return_initiated
      review_submitted
      reorder_click
    🤝 Engagement
      email_capture
      newsletter_signup
      loyalty_enroll
      social_share
      live_chat_open
      store_locator_use
```

---

## Phase 1 — Raw E-Commerce Event Ingestion (Bronze Layer)

**Goal:** Capture every shopper interaction with full fidelity — product impressions, cart mutations, checkout steps, purchase signals. Nothing is dropped.

**E-commerce specific additions:**
- Product context embedded in every event (SKU, price, category at time of interaction)
- Cart snapshot attached to cart/checkout events
- Experiment/A-B test IDs for personalization tracking
- Recommendation slot IDs to attribute discovery

```mermaid
erDiagram
    RAW_ECOM_EVENTS {
        string  event_id              PK
        string  event_type                "add_to_cart / pdp_view / order_placed / etc."
        string  raw_payload               "Full JSON blob (client-side)"
        string  session_id
        string  user_id                   "Logged-in user ID (nullable)"
        string  anonymous_id              "Cookie / device fingerprint"
        string  ip_address
        string  user_agent
        string  page_url
        long    client_timestamp_ms
        long    server_timestamp_ms
        string  ingest_date               "Partition: YYYY-MM-DD"
        string  ingest_hour               "Partition: HH"
        string  source_platform           "web / ios / android / pwa"
        string  store_id                  "For multi-store / multi-region setups"
        string  currency_code             "USD / INR / EUR etc."
        string  ab_experiment_ids         "JSON array of active experiments"
        string  recommendation_slot_id    "Which rec widget triggered"
        string  raw_product_context       "JSON: sku, price, qty, category at event time"
        string  raw_cart_snapshot         "JSON: full cart at time of cart events"
        string  raw_checkout_state        "JSON: step, errors, payment method etc."
    }
```

**Partition layout:**
```
s3://data-lake/raw/ecommerce-clickstream/
  store=in-main/year=2024/month=06/day=14/hour=10/
    events-part-00001.json.gz
```

---

## Phase 2 — Cleansed & Enriched E-Commerce Events (Silver Layer)

**Goal:** Parse product context, validate prices, resolve SKUs to catalog, stitch anonymous → known user, and isolate commerce-critical events into dedicated streams.

**Key e-commerce enrichments:**
- Parse `raw_product_context` → structured product fields
- Join to product catalog for canonical name, brand, hierarchy
- Validate prices (flag anomalies vs. catalog price)
- Resolve coupon codes → campaign IDs
- Identify abandoned cart signals
- Tag funnel stage per event

```mermaid
erDiagram
    CLEAN_ECOM_EVENTS {
        string    event_id            PK
        string    event_type
        string    funnel_stage            "discovery / consideration / decision / purchase / retention"
        timestamp event_ts
        string    session_id
        string    user_id
        string    anonymous_id
        string    source_platform
        string    store_id
        string    currency_code
        boolean   is_bot
        boolean   is_duplicate
        boolean   is_test_order
    }

    CLEAN_PRODUCT_INTERACTIONS {
        string    event_id            PK
        string    sku_id                  "Resolved from raw context"
        string    product_id              "Parent product (groups variants)"
        string    product_name
        string    brand_name
        string    category_l1
        string    category_l2
        string    category_l3
        float     interaction_price       "Price shown at interaction time"
        float     catalog_price           "Current catalog price"
        float     discount_pct            "% off at time of event"
        string    size_selected
        string    color_selected
        int       quantity
        boolean   is_price_anomaly
        string    inventory_status        "in_stock / low_stock / out_of_stock"
        string    recommendation_slot_id
        boolean   is_recommended_product
    }

    CLEAN_CART_EVENTS {
        string    event_id            PK
        string    cart_action             "add / remove / quantity_change / view"
        string    cart_id
        int       cart_item_count_after
        float     cart_value_after
        float     cart_value_before
        float     cart_value_delta
        string    coupon_code_applied
        boolean   coupon_valid
        float     coupon_discount_amount
        json      cart_items_snapshot     "Array of {sku, qty, price}"
    }

    CLEAN_CHECKOUT_EVENTS {
        string    event_id            PK
        string    checkout_step           "start / address / payment / review / confirm"
        int       checkout_step_number
        string    payment_method
        string    shipping_method
        float     order_total
        float     shipping_cost
        float     tax_amount
        float     discount_total
        string    error_code              "If step failed"
        string    error_message
        boolean   is_guest_checkout
        int       time_on_step_sec
    }

    CLEAN_ORDER_EVENTS {
        string    event_id            PK
        string    order_id
        string    order_status            "placed / confirmed / failed"
        float     gmv                     "Gross Merchandise Value"
        float     net_revenue             "GMV minus discounts"
        int       item_count
        string    payment_method
        string    payment_status
        boolean   is_first_order
        boolean   is_repeat_order
        string    coupon_code
        float     coupon_discount
    }

    CLEAN_ECOM_EVENTS        ||--o{ CLEAN_PRODUCT_INTERACTIONS : "has product context"
    CLEAN_ECOM_EVENTS        ||--o{ CLEAN_CART_EVENTS          : "has cart context"
    CLEAN_ECOM_EVENTS        ||--o{ CLEAN_CHECKOUT_EVENTS      : "has checkout context"
    CLEAN_ECOM_EVENTS        ||--o{ CLEAN_ORDER_EVENTS         : "has order context"
```

---

## Phase 3 — Core E-Commerce Dimensional Model (Gold Layer)

**Goal:** Build a full star schema around the shopper journey — from product discovery through purchase. Introduce the **product**, **order**, **promotion**, and **inventory** dimensions.

```mermaid
erDiagram
    FACT_ECOM_EVENTS {
        string    event_sk             PK
        string    event_id
        string    session_sk           FK
        string    user_sk              FK
        string    product_sk           FK   "NULL for non-product events"
        string    order_sk             FK   "NULL for non-order events"
        string    promotion_sk         FK   "NULL if no promo active"
        string    page_sk              FK
        string    device_sk            FK
        string    geo_sk               FK
        string    date_sk              FK
        string    event_type
        string    funnel_stage
        timestamp event_ts
        int       event_seq_in_session
        float     interaction_price
        int       quantity
        float     cart_value_at_event
        float     revenue_attributed
        boolean   is_conversion
        boolean   is_add_to_cart
        boolean   is_checkout_start
        boolean   is_purchase
        boolean   is_refund
        boolean   is_wishlist_add
        boolean   is_from_recommendation
        string    ab_experiment_ids
    }

    DIM_PRODUCT {
        string    product_sk           PK
        string    product_id
        string    sku_id
        string    product_name
        string    brand_name
        string    category_l1
        string    category_l2
        string    category_l3
        float     list_price
        float     cost_price
        float     margin_pct
        string    product_type          "simple / bundle / configurable / digital"
        string    gender_target
        string    age_group
        boolean   is_new_arrival
        boolean   is_bestseller
        boolean   is_private_label
        date      launch_date
        string    inventory_status
    }

    DIM_ORDER {
        string    order_sk             PK
        string    order_id
        string    user_sk              FK
        string    session_sk           FK
        timestamp order_placed_ts
        float     gmv
        float     net_revenue
        float     discount_total
        float     shipping_cost
        float     tax_amount
        int       item_count
        int       unique_skus
        string    payment_method
        string    shipping_method
        boolean   is_first_order
        boolean   is_repeat_order
        boolean   is_guest_order
        boolean   has_promotion
        string    coupon_code
        string    order_status
    }

    DIM_PROMOTION {
        string    promotion_sk         PK
        string    promotion_id
        string    promotion_name
        string    promotion_type        "coupon / flash_sale / bundle / loyalty / bank_offer"
        float     discount_value
        string    discount_type         "pct / fixed / free_shipping"
        date      start_date
        date      end_date
        string    applicable_categories
        string    min_order_value
        boolean   is_stackable
        string    channel_restriction   "email / app_only / all"
    }

    DIM_SESSION {
        string    session_sk           PK
        string    session_id
        string    user_sk              FK
        timestamp session_start_ts
        timestamp session_end_ts
        int       session_duration_sec
        int       pageview_count
        int       product_views
        int       add_to_cart_count
        int       checkout_starts
        int       orders_placed
        float     session_revenue
        string    entry_page_type       "homepage / pdp / category / search / campaign"
        string    exit_page_type
        string    acquisition_channel
        string    utm_campaign
        boolean   is_bounce
        boolean   has_purchase
        boolean   has_cart_abandonment
        string    source_platform
    }

    DIM_USER {
        string    user_sk              PK
        string    user_id
        string    anonymous_id
        string    user_segment          "new / returning / vip / at-risk / lapsed"
        string    loyalty_tier          "bronze / silver / gold / platinum"
        int       lifetime_orders
        float     lifetime_revenue
        float     avg_order_value
        timestamp first_order_ts
        timestamp last_order_ts
        int       days_since_last_order
        string    preferred_category
        string    preferred_payment
        boolean   is_email_subscriber
        boolean   is_app_user
        string    acquisition_channel
        string    country_code
    }

    DIM_PAGE {
        string    page_sk              PK
        string    page_url
        string    page_type             "homepage / plp / pdp / search / cart / checkout / confirmation"
        string    page_category
        string    campaign_id           "For landing pages"
    }

    DIM_DEVICE {
        string    device_sk            PK
        string    device_type
        string    browser_name
        string    os_name
        string    source_platform
    }

    DIM_GEO {
        string    geo_sk              PK
        string    country_code
        string    country_name
        string    region
        string    city
        string    timezone
        string    tier                  "metro / tier2 / tier3"
    }

    DIM_DATE {
        string    date_sk             PK
        date      date_value
        int       year
        int       month
        int       day_of_week
        boolean   is_weekend
        boolean   is_sale_day          "Big Billion Day / Prime Day etc."
        string    sale_event_name
        boolean   is_holiday
    }

    FACT_ECOM_EVENTS }o--|| DIM_PRODUCT   : "interacts with"
    FACT_ECOM_EVENTS }o--|| DIM_ORDER     : "generates"
    FACT_ECOM_EVENTS }o--|| DIM_PROMOTION : "under promotion"
    FACT_ECOM_EVENTS }o--|| DIM_SESSION   : "within session"
    FACT_ECOM_EVENTS }o--|| DIM_USER      : "by user"
    FACT_ECOM_EVENTS }o--|| DIM_PAGE      : "on page"
    FACT_ECOM_EVENTS }o--|| DIM_DEVICE    : "via device"
    FACT_ECOM_EVENTS }o--|| DIM_GEO       : "from location"
    FACT_ECOM_EVENTS }o--|| DIM_DATE      : "on date"
```

---

## Phase 4 — E-Commerce Aggregated Data Marts (Platinum Layer)

**Goal:** Power merchandising dashboards, marketing attribution, funnel analysis, and inventory-demand signals with pre-rolled business metrics.

```mermaid
erDiagram
    MART_PRODUCT_DAILY {
        string    product_sk           PK
        date      activity_date        PK
        string    category_l1          PK
        int       pdp_views
        int       unique_shoppers
        int       add_to_cart_count
        int       wishlist_adds
        int       checkout_starts
        int       units_sold
        float     gross_revenue
        float     net_revenue
        float     cart_to_purchase_rate
        float     view_to_cart_rate
        float     avg_selling_price
        int       returns_initiated
        float     return_rate
        int       review_submits
        float     avg_review_rating
        boolean   is_out_of_stock_any_period
    }

    MART_SHOPPING_FUNNEL_DAILY {
        date      activity_date        PK
        string    channel              PK
        string    device_type          PK
        string    category_l1          PK
        int       sessions
        int       product_view_sessions
        int       add_to_cart_sessions
        int       checkout_start_sessions
        int       checkout_complete_sessions
        float     session_to_pdp_rate
        float     pdp_to_atc_rate
        float     atc_to_checkout_rate
        float     checkout_to_purchase_rate
        float     overall_conversion_rate
        int       cart_abandonment_sessions
        float     cart_abandonment_rate
        float     avg_items_in_abandoned_cart
        float     avg_value_in_abandoned_cart
    }

    MART_CATEGORY_DAILY {
        string    category_l1          PK
        string    category_l2          PK
        date      activity_date        PK
        int       unique_shoppers
        int       sessions_with_category_view
        int       products_viewed
        int       atc_events
        int       units_sold
        float     gross_revenue
        float     conversion_rate
        float     avg_discount_pct
        float     avg_basket_size
        int       search_to_category_sessions
    }

    MART_MARKETING_ATTRIBUTION_DAILY {
        date      activity_date        PK
        string    channel              PK
        string    utm_source           PK
        string    utm_campaign         PK
        string    device_type          PK
        int       sessions
        int       new_users
        int       orders
        float     gross_revenue
        float     net_revenue
        float     discount_given
        float     avg_order_value
        float     conversion_rate
        float     revenue_per_session
        float     estimated_cac        "If ad spend data joined"
        float     roas                 "Return on Ad Spend"
    }

    MART_BASKET_ANALYSIS {
        string    product_a_sk         PK
        string    product_b_sk         PK
        date      analysis_month       PK
        int       co_occurrence_count
        float     support_pct
        float     confidence_pct
        float     lift_score
        boolean   is_strong_association  "lift > 2.0"
        string    recommendation_type    "frequently_bought_together / people_also_viewed"
    }

    MART_COHORT_PURCHASE_BEHAVIOR {
        date      cohort_month         PK  "Month of first purchase"
        int       months_since_first   PK
        int       cohort_size
        int       active_buyers
        float     retention_rate
        float     avg_orders_per_buyer
        float     avg_revenue_per_buyer
        float     cumulative_ltv
        float     repurchase_rate
    }

    MART_SEARCH_PERFORMANCE_DAILY {
        date      activity_date        PK
        string    search_query         PK
        int       search_count
        int       sessions_with_query
        int       zero_result_count
        float     zero_result_rate
        int       click_count
        int       atc_after_search
        int       orders_after_search
        float     search_to_purchase_rate
        float     avg_position_clicked
    }

    MART_SHOPPING_FUNNEL_DAILY   ||--o{ MART_PRODUCT_DAILY         : "drives"
    MART_MARKETING_ATTRIBUTION_DAILY ||--o{ MART_SHOPPING_FUNNEL_DAILY : "generates"
    MART_PRODUCT_DAILY           ||--o{ MART_BASKET_ANALYSIS         : "analyzed in"
    MART_COHORT_PURCHASE_BEHAVIOR ||--o{ MART_MARKETING_ATTRIBUTION_DAILY : "informed by"
```

**Business KPI surface:**

| Mart | Primary KPIs | Refresh |
|---|---|---|
| `mart_product_daily` | View-to-Cart, Cart-to-Buy, Return Rate | Daily |
| `mart_shopping_funnel_daily` | CVR, Cart Abandonment Rate, Checkout Drop-off | Daily |
| `mart_category_daily` | Category GMV, Attach Rate, Avg Basket | Daily |
| `mart_marketing_attribution_daily` | ROAS, CAC, Revenue/Session | Daily |
| `mart_basket_analysis` | Lift Score, Affinity Pairs, Bundle Opportunities | Weekly |
| `mart_cohort_purchase_behavior` | Repeat Purchase Rate, LTV Curve | Monthly |
| `mart_search_performance_daily` | Zero-Result Rate, Search CVR | Daily |

---

## Phase 5 — E-Commerce Feature Store & ML Layer

**Goal:** Power the AI engine of the e-commerce platform — purchase propensity scoring, next-product recommendation, dynamic pricing signals, churn prediction, and cart abandonment recovery.

```mermaid
erDiagram
    FEATURE_SHOPPER_BEHAVIORAL {
        string    user_id               PK
        timestamp feature_ts            PK
        int       version               PK

        float     sessions_7d
        float     sessions_28d
        float     pdp_views_7d
        float     unique_products_viewed_7d
        float     unique_categories_viewed_7d
        float     search_queries_7d
        float     atc_events_7d
        float     wishlist_size_current
        float     checkout_starts_7d
        float     orders_7d
        float     orders_28d
        float     orders_90d
        float     gmv_28d
        float     gmv_90d
        float     avg_order_value_lifetime
        float     days_since_last_order
        float     days_since_last_session
        float     return_rate_lifetime
        float     coupon_usage_rate_lifetime
        float     avg_discount_pct_accepted
        float     review_submission_rate
        float     app_session_pct_28d
        float     mobile_session_pct_28d
    }

    FEATURE_SHOPPER_PRODUCT_AFFINITY {
        string    user_id               PK
        timestamp feature_ts            PK
        int       version               PK

        json      top_categories_7d         "Ranked [{cat, score}]"
        json      top_brands_7d
        json      top_categories_28d
        json      top_brands_28d
        json      price_range_preference    "{min, max, median_purchased}"
        float     premium_brand_affinity_score
        float     discount_sensitivity_score
        float     new_arrival_affinity_score
        float     bestseller_preference_score
        string    dominant_shopping_persona  "deal-hunter / trend-follower / loyal-brand / explorer"
        float     cross_category_explorer_score
        json      repeat_purchased_skus      "SKUs bought 2+ times"
    }

    FEATURE_SESSION_REALTIME {
        string    session_id            PK
        timestamp feature_ts            PK

        int       events_count
        int       pages_viewed
        int       products_viewed
        int       atc_count
        float     cart_value_current
        int       cart_items_current
        float     time_elapsed_sec
        string    last_page_type
        string    current_funnel_stage
        boolean   has_applied_coupon
        boolean   has_search_intent
        boolean   has_cart_intent
        boolean   has_checkout_intent
        float     exit_intent_score
        float     cart_abandonment_risk_score
        float     purchase_propensity_score
        string    recommended_intervention   "nudge_coupon / show_reviews / urgency_badge / none"
    }

    FEATURE_PRODUCT_DEMAND {
        string    product_sk            PK
        timestamp feature_ts            PK

        float     views_1d
        float     views_7d
        float     atc_1d
        float     atc_7d
        float     units_sold_1d
        float     units_sold_7d
        float     view_velocity_trend       "7d vs 28d ratio"
        float     atc_velocity_trend
        float     demand_spike_score
        float     price_elasticity_score
        float     return_rate_28d
        float     wishlist_count_current
        int       stock_units_remaining
        float     stockout_risk_score
        string    demand_signal              "trending / stable / declining / seasonal_peak"
    }

    FEATURE_SEARCH_INTENT {
        string    user_id               PK
        string    session_id            PK
        timestamp feature_ts            PK

        json      queries_in_session         "Ordered list of search terms"
        string    dominant_intent_category
        float     intent_confidence_score
        boolean   is_navigational            "Looking for specific product"
        boolean   is_informational           "Browsing / researching"
        boolean   is_transactional           "Ready to buy"
        float     time_to_convert_predicted_sec
        json      suggested_product_sks      "Real-time recommendation output"
    }

    ML_LABEL_STORE_ECOM {
        string    user_id               PK
        date      label_date            PK
        string    label_type            PK

        boolean   label_purchase_next_7d
        boolean   label_purchase_next_30d
        boolean   label_churn_next_90d       "No purchase in 90d"
        boolean   label_high_value_next_30d  "AOV > 2x avg"
        float     label_predicted_ltv_12m
        string    label_next_category
        boolean   label_coupon_redeemer
        boolean   label_returner
        boolean   is_training
        boolean   is_validation
        boolean   is_test
        timestamp label_created_ts
    }

    FEATURE_SHOPPER_BEHAVIORAL     ||--o{ ML_LABEL_STORE_ECOM         : "trains purchase model"
    FEATURE_SHOPPER_PRODUCT_AFFINITY ||--o{ ML_LABEL_STORE_ECOM       : "trains rec model"
    FEATURE_SESSION_REALTIME       ||--o{ ML_LABEL_STORE_ECOM         : "online inference"
    FEATURE_PRODUCT_DEMAND         ||--o{ ML_LABEL_STORE_ECOM         : "trains demand model"
    FEATURE_SEARCH_INTENT          ||--o{ ML_LABEL_STORE_ECOM         : "trains intent model"
```

**ML Use Cases & Feature Mapping:**

```mermaid
flowchart LR
    subgraph Features["Feature Store"]
        F1[Shopper Behavioral]
        F2[Product Affinity]
        F3[Session Real-Time]
        F4[Product Demand]
        F5[Search Intent]
    end

    subgraph Models["ML Models"]
        M1[🛒 Purchase\nPropensity]
        M2[🔁 Repeat Purchase\n& Churn]
        M3[🎯 Next Product\nRecommendation]
        M4[💸 Dynamic\nPricing]
        M5[🚨 Cart Abandonment\nRecovery]
        M6[🔍 Search\nRanking]
        M7[📦 Demand\nForecasting]
    end

    subgraph Actions["Business Actions"]
        A1[Show personalized\nhomepage]
        A2[Trigger retention\nemail / push]
        A3[Rank PLP /\nCarousel items]
        A4[Adjust price\nbadge & urgency]
        A5[Send abandon cart\nnudge + coupon]
        A6[Rerank search\nresults]
        A7[Replenish inventory\nearly]
    end

    F1 --> M1 --> A1
    F1 --> M2 --> A2
    F2 --> M3 --> A3
    F4 --> M4 --> A4
    F3 --> M5 --> A5
    F5 --> M6 --> A6
    F4 --> M7 --> A7

    style Features fill:#1e3a5f,color:#93c5fd,stroke:#2563eb
    style Models fill:#1a3a2f,color:#6ee7b7,stroke:#059669
    style Actions fill:#3b2a1a,color:#fcd34d,stroke:#d97706
```

---

## Full E-Commerce Phase Summary

```mermaid
flowchart TD
    subgraph P1["Phase 1 — Bronze: Raw E-Com Events"]
        R1["raw_ecom_events\nEvent · Session · User · Product Context JSON\nCart Snapshot · Checkout State · AB Tests"]
    end

    subgraph P2["Phase 2 — Silver: Cleansed & Enriched"]
        C1[clean_ecom_events]
        C2[clean_product_interactions\nSKU · Brand · Category · Price at interaction]
        C3[clean_cart_events\nCart delta · Coupon · Snapshot]
        C4[clean_checkout_events\nStep · Payment · Errors · Duration]
        C5[clean_order_events\nGMV · Net Revenue · First Order Flag]
        C1 --- C2
        C1 --- C3
        C1 --- C4
        C1 --- C5
    end

    subgraph P3["Phase 3 — Gold: Dimensional Model"]
        F1[fact_ecom_events]
        D1[dim_product\nSKU · Brand · Category · Margin]
        D2[dim_order\nGMV · Items · Payment · First/Repeat]
        D3[dim_promotion\nDiscount type · Value · Validity]
        D4[dim_session\nFunnel · Channel · Cart abandonment flag]
        D5[dim_user\nLoyalty tier · LTV · Segment]
        D6[dim_geo · dim_device · dim_date\nTier · Sale day flag]
        F1 --- D1
        F1 --- D2
        F1 --- D3
        F1 --- D4
        F1 --- D5
        F1 --- D6
    end

    subgraph P4["Phase 4 — Platinum: Business Marts"]
        M1[mart_product_daily\nView-to-Cart · Return Rate]
        M2[mart_shopping_funnel_daily\nCVR · Cart Abandonment Rate]
        M3[mart_marketing_attribution_daily\nROAS · CAC · Revenue per session]
        M4[mart_basket_analysis\nLift · Affinity · Bundle pairs]
        M5[mart_cohort_purchase_behavior\nRepeat Rate · LTV curve]
        M6[mart_search_performance_daily\nZero Result Rate · Search CVR]
    end

    subgraph P5["Phase 5 — ML: Feature Store & Labels"]
        FS1[feature_shopper_behavioral\nRFM · Engagement · Return rate]
        FS2[feature_shopper_product_affinity\nCategory scores · Persona · Price range]
        FS3[feature_session_realtime\nFunnel stage · Abandon risk · Propensity]
        FS4[feature_product_demand\nVelocity · Stockout risk · Spike score]
        FS5[feature_search_intent\nNavigational / Transactional · Suggested SKUs]
        FS6[ml_label_store_ecom\nPurchase · Churn · LTV · Next Category]
    end

    P1 -->|"Parse · Validate · Enrich\nSKU resolution · Price validation"| P2
    P2 -->|"Session stitch · Identity resolve\nOrder assembly · Funnel tagging"| P3
    P3 -->|"Pre-aggregate · Basket mining\nCohort rollups · Attribution"| P4
    P4 -->|"Window features · Lag signals\nVelocity scores · Sequence models"| P5

    style P1 fill:#1e293b,color:#94a3b8,stroke:#334155
    style P2 fill:#1e3a5f,color:#93c5fd,stroke:#2563eb
    style P3 fill:#1a3a2f,color:#6ee7b7,stroke:#059669
    style P4 fill:#3b2a1a,color:#fcd34d,stroke:#d97706
    style P5 fill:#2d1b4e,color:#c4b5fd,stroke:#7c3aed
```

---

## E-Commerce vs Generic: What's Different at Each Phase

| Phase | Generic Clickstream | E-Commerce Addition |
|---|---|---|
| **1 — Raw** | Event, URL, UA, IP | + Product context JSON, cart snapshot, checkout state, AB test IDs |
| **2 — Cleansed** | Parse URL, geo, device | + SKU resolution, price validation, coupon parsing, funnel stage tagging |
| **3 — Dimensional** | Session, User, Page, Device | + `dim_product`, `dim_order`, `dim_promotion`; cart abandonment & purchase flags |
| **4 — Aggregated** | Page metrics, acquisition | + Basket analysis, product performance, ROAS, Zero-result search, Cohort LTV |
| **5 — Feature Store** | Behavioral features, intent | + Purchase propensity, cart abandon risk, demand velocity, product affinity persona |
