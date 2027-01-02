# EZ Meals MCP Server

**Persistent kitchen memory, recipe management, and meal planning for your AI assistant.**

Connect [EZ Meals](https://ezmealsplan.com) to Claude, ChatGPT, Gemini, Cursor, VS Code, or any MCP-compatible assistant so your AI actually knows how your household cooks, plans, and shops—without you re-explaining your family's habits every week.

---

## What It Solves

Generic AI meal planners forget everything between chats. EZ Meals gives your assistant persistent, structured access to your household's **Kitchen Playbook**, cookbook, weekly meal plan, and shopping lists:

- **Kitchen Playbook (Persistent Memory):** Save your family's pinned brands (e.g., *Old El Paso taco seasoning*, *Kerrygold butter*), preferred stores (e.g., *Walmart* vs. *Kroger*), value strategy (`cheapest_available`, `on_sale_first`, `brand_loyal`), pack size preferences, organic rules, allergen exclusions, and weeknight/weekend cook-time budgets.
- **Real-Life Meal Planning:** Track eating-out and away nights (`eating_out`), link leftover nights directly to the batch-friendly meal you cooked earlier in the week (`leftovers`), handle quick-assemble or flexible nights, override headcount per day (`servings_override`), and plan across multiple household audiences (e.g., **Main**, **Kids**, **Toddler**).
- **Accurate Grocery Lists & Retailer Handoff:** Compute net groceries (`calculate_grocery_delta`)—automatically counting `eating_out`, `leftovers`, and `flexible` nights as zero new groceries—and annotate every item with your Kitchen Playbook brand, store, and SKU hints for seamless handoff to grocery delivery or retailer MCPs.

---

## Server Details

| Property | Value |
| :--- | :--- |
| **Remote MCP URL** | `https://mcp.ezmealsplan.com/mcp` |
| **Server Name** | `EzMeals` |
| **Version** | `1.2.0` |
| **Transport** | Streamable HTTP (stateless) |
| **Authentication** | OAuth 2.1 (Bearer JWT — no API keys or local runtime required) |
| **OAuth Discovery (RFC 9728)** | `https://mcp.ezmealsplan.com/.well-known/oauth-protected-resource` |
| **OAuth Scopes** | `openid`, `profile`, `email`, `public_metadata`, `offline_access` |

---

## How to Connect

> **Prerequisite:** You need an EZ Meals account with an active **Household Pro** subscription. You can also view your household's connection details anytime at [ezmealsplan.com/connect-ai](https://ezmealsplan.com/connect-ai).

### Claude (Claude.ai / Claude Desktop)

1. Open **Claude** and go to **Settings → Connectors**.
2. Click **Add custom connector**.
3. Enter the Remote MCP Server URL:
   ```text
   https://mcp.ezmealsplan.com/mcp
   ```
4. Click **Connect** and sign in with your EZ Meals account to authorize your household.

### ChatGPT

1. Open **ChatGPT** and go to **Settings → Apps & Connectors** (enable Developer / MCP Connectors if required by your plan).
2. Create a new remote MCP connector pointing to:
   ```text
   https://mcp.ezmealsplan.com/mcp
   ```
3. Choose **OAuth** authentication and complete the EZ Meals login flow to authorize your household.
4. Enable the **EZ Meals** connector in a new chat.

### Gemini / Antigravity

Add the remote Streamable HTTP server to your MCP client configuration (or via Extensions / Connected Apps where supported):

```json
{
  "mcpServers": {
    "ezmeals": {
      "serverUrl": "https://mcp.ezmealsplan.com/mcp"
    }
  }
}
```

Sign in with your EZ Meals account when prompted to complete OAuth authorization.

### Cursor / VS Code

Add EZ Meals to your `.cursor/mcp.json` (Cursor) or `.vscode/mcp.json` (VS Code):

**Cursor (`.cursor/mcp.json`):**
```json
{
  "mcpServers": {
    "ezmeals": {
      "url": "https://mcp.ezmealsplan.com/mcp"
    }
  }
}
```

**VS Code (`.vscode/mcp.json`):**
```json
{
  "servers": {
    "ezmeals": {
      "type": "http",
      "url": "https://mcp.ezmealsplan.com/mcp"
    }
  }
}
```

### Verify Your Connection

Once connected, paste this prompt into your AI assistant to verify authentication and update your live **Connected** status in EZ Meals Settings:

> *"Test my EzMeals connection, check my Kitchen Playbook, and tell me what's on my meal plan this week."*

---

## Example Prompts

Copy and paste any of these right after connecting:

1. **Plan a realistic week with leftovers, eating out, and headcount changes:**
   > *"Plan next week starting Monday. We're eating out Friday, keep Thursday under 20 minutes with no leftovers, plan leftovers on Wednesday from Tuesday's dinner, and set Monday–Tuesday to 2 servings since it's just the two of us."*

2. **Dictate or paste a new family recipe:**
   > *"Save this recipe to EZ Meals: Sheet Pan Lemon Garlic Chicken — 2 lbs chicken thighs, 1 lb baby potatoes, 1 lb green beans, 3 tbsp olive oil, 4 cloves minced garlic, juice of 1 lemon, salt & pepper. Toss and roast at 425°F for 35 minutes. Serves 4, makes great leftovers."*

3. **Generate a Kitchen Playbook-resolved grocery list (with multi-store split):**
   > *"Calculate our grocery delta for this week—skip olive oil and garlic since we have them in the pantry—then generate a shopping list and tag produce and milk for Kroger and pantry staples for Walmart."*

4. **Update your persistent Kitchen Playbook:**
   > *"We always buy Kerrygold salted butter and get our milk at Kroger. Save those to my Kitchen Playbook and update our weeknight cook-time budget to 35 minutes."*

---

## Available Tools & Resources

All tools and resources are scoped strictly to the authenticated user's active household.

### Recipes

| Tool | Description | Key Parameters |
| :--- | :--- | :--- |
| `search_recipes` | Search the household cookbook and return `total_count` plus compact recipe summaries (including audiences and seasonal ratings). | `query`, `recipe_type`, `season`, `audience`, `makes_leftovers`, `max_prep_minutes`, `max_total_minutes`, `limit`, `offset` |
| `describe_recipe` | Retrieve full recipe details (ingredients, instructions, prep/cook times, servings, calories, macros, tags, audiences, seasonal ratings). | `recipe_id` *(required)* |
| `create_recipe` | Directly create and save a structured recipe record (ingredients, instructions, times, servings, macros, tags, audiences, seasonal ratings) without AI re-parsing. Defaults `seasonal_ratings` to `All: Average` when omitted. | `name` *(required)*, `recipe_type`, `instructions`, `makes_leftovers`, `prep_time_minutes`, `cook_time_minutes`, `cost_rating`, `servings`, `calories`, `protein_g`, `carbs_g`, `fat_g`, `macros`, `tags`, `audiences`, `seasonal_ratings`, `ingredients` |
| `dictate_recipe` | Parse raw unstructured recipe text or voice dictation using AI (ingredients, instructions, times, servings, calories, macros) and save it to the cookbook (defaults `seasonal_ratings` to `All: Average` when omitted). | `dictation` *(required)*, `audiences`, `seasonal_ratings` |
| `import_recipe_from_url` | Fetch a public recipe webpage URL, extract structured recipe details using JSON-LD and AI parsing, and save it to the cookbook. | `url` *(required)*, `audiences`, `seasonal_ratings` |
| `update_recipe` | Partially update an existing recipe; omitted fields remain unchanged. | `recipe_id` *(required)*, `name`, `recipe_type`, `makes_leftovers`, `prep_time_minutes`, `cook_time_minutes`, `cost_rating`, `servings`, `calories`, `protein_g`, `carbs_g`, `fat_g`, `macros`, `tags`, `audiences`, `seasonal_ratings`, `ingredients`, `instructions` |

### Meal Planning

| Tool | Description | Key Parameters |
| :--- | :--- | :--- |
| `list_meal_plans` | List recent saved weekly meal plans for the household along with recurring weekly standing days. | *(none)* |
| `search_meal_plan` | Retrieve a compact weekly meal plan summary (starting Monday) containing the given date. | `date` (`YYYY-MM-DD`, defaults to today) |
| `describe_meal_plan` | Show a compact weekly meal plan (days, slot types, statuses, and lightweight dish summaries) by plan ID. | `plan_id` *(required)* |
| `get_meal_plan_day` | Retrieve status, dishes, manual description, servings override, and leftover link for a specific day. | `day_id` *(required)* |
| `regenerate_meal_plan_day` | Re-roll a single meal plan day (`day_id`, optionally excluding a recipe) or a single dish slot (`dish_id`) using seasonal ratings and cooldown rules. | `day_id`, `exclude_recipe_id`, `dish_id` |
| `update_meal_plan_day` | Update a day's slot type (`cook`, `pinned`, `leftovers`, `eating_out`, `quick_assemble`, `flexible`, `ad_hoc`), pin one or multiple dishes, set servings override, or link leftovers. | `day_id` *(required)*, `slot_type`, `recipe_id`, `recipe_ids`, `dishes`, `append_dishes`, `manual_description`, `servings_override`, `leftover_source_day_id` |
| `batch_update_meal_plan_days` | Apply multiple day updates (by `day_id` or `YYYY-MM-DD` `date`) in one call and return the updated compact weekly plan. | `updates` *(required)*, `plan_id` |
| `swap_meal_plan_days` | Swap two days in a weekly meal plan with automatic leftover dependency conflict checks. | `day_a_id` *(required)*, `day_b_id` *(required)*, `confirm_break_leftovers` |
| `generate_meal_plan` | Generate or update a weekly meal plan starting on a Monday with upfront `day_overrides`. Preserves existing locked slots (`eating_out`, `leftovers`, `pinned`, `flexible`, `quick_assemble`) unless `force_overwrite=true`. | `week_start_date` *(required)*, `audience_id`, `fill_gaps_only`, `force_overwrite`, `day_overrides` |

### Kitchen Playbook, Standing Days & Household Settings

| Tool | Description | Key Parameters |
| :--- | :--- | :--- |
| `get_kitchen_playbook` | Read the household's resolved Kitchen Playbook (effective shopping cascade, dietary/allergen guardrails, weekly cadence, standing/away days, and pinned brand preferences). | *(none)* |
| `update_kitchen_playbook` | Add, update, or clear household Kitchen Playbook overrides (`clear_fields` or `reset_all=true` cleanly restores system defaults). The first entry in `preferred_stores` acts as the household's primary default grocery store. | `value_strategy`, `pack_size`, `substitution_tolerance`, `organic_rule`, `nutrition_defaults`, `allergens_exclusions`, `category_exceptions`, `preferred_stores`, `target_cook_nights`, `target_leftover_nights`, `weeknight_max_minutes`, `weekend_max_minutes`, `clear_fields`, `reset_all` |
| `update_standing_days` | Add, update, remove, or replace recurring weekly standing/reserved days (e.g., Friday Eating Out, Tuesday Taco Night, Wednesday Leftovers). | `upsert`, `remove_days`, `replace_all` |
| `set_ingredient_preference` | Create, partially edit, rename, or remove (`remove=true`) a pinned brand, preferred store, pack size, notes, or retailer SKU hints for a normalized ingredient. Consent-based write-back. | `ingredient_name` *(required)*, `new_ingredient_name`, `preferred_brand`, `preferred_store`, `pack_size_preference`, `notes`, `retailer_sku_hints`, `remove` |
| `list_meal_types` | List built-in and custom household meal/recipe types. | *(none)* |
| `create_meal_type` | Create a custom household meal/recipe type (e.g., `Breakfast`, `Lunch`, `Slow Cooker`). | `name` *(required)* |
| `create_audience` | Create a custom household audience tag (e.g., `Kids`, `Toddler`) for audience-specific recipes and meal planning. | `name` *(required)* |

### Shopping Lists, Grocery Delta & Sharing

| Tool | Description | Key Parameters |
| :--- | :--- | :--- |
| `calculate_grocery_delta` | Compute net groceries needed for a weekly meal plan, honoring `eating_out`/`leftovers`/`flexible` slots (0 new groceries), `servings_override` scaling, pantry exclusions, and Kitchen Playbook annotations. | `plan_id`, `exclude_pantry_items` |
| `list_shopping_lists` | List active saved shopping lists for the household (ID, name, status, timestamps). | `limit` |
| `get_shopping_list` | Retrieve items on the latest active or specified shopping list with optional store filtering (`Target`, `Walmart`, `Kroger`, `unassigned`), deterministic store fallback (`explicit store` → `pinned preferred_store` → `preferred_stores[0]`), purchased filter, and Kitchen Playbook guidance. | `list_id`, `store`, `include_purchased` |
| `generate_shopping_list` | Generate a new shopping list from one or more meal plans (`plan_id` or `plan_ids`) using AI ingredient aggregation guided by Kitchen Playbook `pinned_ingredients` and shopping rules, with deterministic store tagging (`pinned preferred_store` → `preferred_stores[0]`). | `plan_id`, `plan_ids`, `name` |
| `rename_shopping_list` | Rename an active saved shopping list. | `name` *(required)*, `list_id` |
| `add_shopping_list_item` | Atomically append a single item or a batch `items` array to an active shopping list, cascading store tags from Kitchen Playbook (`pinned preferred_store` → `preferred_stores[0]`) when `store` is omitted. | `item_description`, `quantity`, `category`, `store`, `items`, `list_id` |
| `update_shopping_list_items` | Batch update existing shopping list items (matched by `item_id` or `item_description`) to split stores, override a store for one trip, check off `is_purchased`, or edit quantity/category/description. | `updates` *(required)*, `list_id` |
| `remove_shopping_list_items` | Remove one or more items from a shopping list by ID or description. | `list_id`, `item_ids`, `item_descriptions` |
| `delete_shopping_list` | Soft-delete a saved shopping list. | `list_id` *(required)* |
| `create_share_link` | Generate a time-limited public `ezmealsplan.com` share link for a household recipe (30-day expiry) or shopping list (default 8h, max 168h). | `recipe_id`, `shopping_list_id`, `duration_hours` |

### Connection & Setup

| Tool | Description | Key Parameters |
| :--- | :--- | :--- |
| `test_connection` | Verify authenticated MCP connectivity for the household, update the live **Connected** status in EZ Meals Settings, and return Kitchen Playbook readiness. | `client_name` |
| `get_mcp_setup_handoff` | Retrieve the household's MCP URL, OAuth Client ID (Household ID), setup link, and concise setup guides for Claude, Gemini, ChatGPT, and other clients. | `target_platform` |

### Resources

| URI | Name | MIME Type | Description |
| :--- | :--- | :--- | :--- |
| `resource://household/kitchen_playbook` | Household Kitchen Playbook | `application/json` | Resolved effective Kitchen Playbook (system defaults merged with household overrides), dietary/allergen guardrails, standing/away days, and pinned ingredient brands. |
| `resource://household/ingredient_preferences` | Household Ingredient Preferences | `application/json` | Normalized household ingredient mappings with preferred brands, preferred stores, pack sizes, notes, and optional retailer SKU hints. |
| `resource://household/audiences` | Household Audiences | `application/json` | Configured household audience tags (e.g., `Main`, `Kids`, `Toddler`) with IDs for audience-specific meal planning. |
| `resource://household/meal_types` | Household Meal Types | `application/json` | Configured built-in and custom household meal/recipe types (e.g., `Main Course`, `Side Dish`, `Breakfast`) with IDs. |

> **Prompts:** The EZ Meals MCP server currently exposes **34 tools** and **4 resources**, with built-in server instructions delivered during MCP initialization (no standalone MCP prompts are registered). Permanent deletions of recipes, accounts, and households are intentionally performed only inside the EZ Meals web and mobile apps.

---

## Pricing & Account Info

- **Free Tier:** Manual recipe management, meal planning, and shopping lists are available free on [ezmealsplan.com](https://ezmealsplan.com).
- **Household Pro ($5/month per household):** Includes full remote MCP server access for your entire household, AI recipe dictation, AI shopping list generation, and Kitchen Playbook memory across all connected AI assistants.

---

## Links & Support

- **Website:** [https://ezmealsplan.com](https://ezmealsplan.com)
- **Connect AI Guide:** [https://ezmealsplan.com/connect-ai](https://ezmealsplan.com/connect-ai)
- **Privacy Policy:** [https://ezmealsplan.com/privacy](https://ezmealsplan.com/privacy)
- **Terms of Service:** [https://ezmealsplan.com/terms](https://ezmealsplan.com/terms)
- **Security:** See [SECURITY.md](./SECURITY.md)
- **Support & Inquiries:** [support@ezmealsplan.com](mailto:support@ezmealsplan.com)

---

*This repository contains public documentation and the Official MCP Registry manifest (`server.json`) for the hosted EZ Meals MCP server. The EZ Meals service, backend, and MCP server implementation are proprietary to **JDE Technical Services LLC**.*
