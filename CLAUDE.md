# CLAUDE.md - AI Assistant Guide for knock2022

## Project Overview

**knock2022** is a Ruby-based data generation utility that creates realistic e-commerce sample data for educational, testing, and analytics purposes. It generates synthetic datasets for an online grocery store, including users, products, orders, and web access logs, designed to be loaded into Google BigQuery for analytics demonstrations.

**Target Dataset:** `aiuto-public.knock2022_simple_ec` (BigQuery)
**Data Period:** October 2022 (Oct 1-31, 2022)
**Locale:** Japan (JST timezone, Japanese products)
**Scale:** 500 users, 1,893 orders, 28,827 access log entries

## Technology Stack

- **Language:** Ruby (no specific version requirement)
- **Framework:** Rails 7.0.4 (used for ActiveSupport utilities, not a web application)
- **Dependency Management:** Bundler 2.2.15
- **Data Format:** CSV (Comma-Separated Values)
- **Target Platform:** Google BigQuery
- **Time Handling:** ISO8601 timestamps, UTC storage, JST-aware generation

## Repository Structure

```
knock2022/
├── csv/                              # Generated CSV output files
│   ├── users.csv                     # 501 rows - User accounts
│   ├── items.csv                     # 10 rows - Product catalog
│   ├── orders.csv                    # 1,893 rows - Purchase transactions
│   ├── order_statements.csv          # 8,430 rows - Order line items
│   └── access_log_transform.csv      # 28,827 rows - Web access logs
│
├── generate_users.rb                 # User generation script
├── generate_order_statements.rb      # Order & product generation script
├── generate_access_log.rb            # Access log generation script
│
├── schema.txt                        # BigQuery table schemas
├── raw_log_sql.txt                   # BigQuery transformation query
├── drop.txt                          # BigQuery table cleanup SQL
│
├── Gemfile                           # Ruby dependencies
├── Gemfile.lock                      # Locked dependency versions
└── .gitignore                        # Git ignore rules
```

## Data Models

### 1. users.csv
**Purpose:** User accounts with registration and email confirmation data

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER | User ID (200001-200500) |
| registered_at | TIMESTAMP | Registration timestamp (UTC) |
| confirmed_at | TIMESTAMP | Email confirmation timestamp (UTC, 80% confirmation rate) |

**Key Logic:**
- 500 users total
- IDs start at 200001
- Registration spread across 20 days in October 2022
- 80% users confirm email (within 30 min to 8+ days)
- 20% remain unconfirmed (confirmed_at = NULL)

### 2. items.csv
**Purpose:** Product catalog for Japanese grocery items

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER | SKU (10001-10010) |
| name | STRING | Product name (Japanese) |
| price | INTEGER | Price in Japanese yen |
| stock | INTEGER | Available inventory |

**Products:**
- 納豆 (Natto) - ¥99
- 卵 (Eggs) - ¥199
- 牛乳 (Milk) - ¥149
- 豆腐 (Tofu) - ¥79
- etc. (10 items total)

### 3. orders.csv
**Purpose:** Purchase transaction records

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER | Order ID |
| user_id | INTEGER | Foreign key to users |
| ordered_at | TIMESTAMP | Purchase timestamp (UTC) |
| total | INTEGER | Order total in yen |

**Key Logic:**
- Only confirmed users can place orders
- Each user places 0-10 random orders
- Orders start 10+ minutes after email confirmation
- Order spacing: 1 hour to 2+ days apart

### 4. order_statements.csv
**Purpose:** Order line items (many-to-many between orders and items)

| Column | Type | Description |
|--------|------|-------------|
| order_id | INTEGER | Foreign key to orders |
| item_id | INTEGER | Foreign key to items |
| quantity | INTEGER | Quantity purchased (1-10) |

**Key Logic:**
- Each order contains 1-8 random items
- Quantities range from 1-10 units per item

### 5. access_log_transform.csv
**Purpose:** Web server access logs with realistic user journeys

| Column | Type | Description |
|--------|------|-------------|
| time | TIMESTAMP | Request timestamp (ISO8601 UTC) |
| date_jst | DATE | Date in JST timezone |
| path | STRING | URL path |
| method | STRING | HTTP method (GET/POST) |
| status_code | STRING | HTTP status (200/302/400) |
| request_id | STRING | UUID for request tracing |
| user_id | INTEGER | Associated user (NULL for anonymous) |

**User Journey Simulation:**
1. **Signup Flow:** GET /signup → POST /signup → GET /signup/activate → POST /signup/activate
2. **Browsing:** 5 random static pages + 10 product page views
3. **Purchase Flow:** Item view → Add to cart → Checkout → Completion
4. **Anonymous Traffic:** 1,000 random static page views

## Data Generation Pipeline

**Execution Order (CRITICAL):**

```bash
# Step 1: Generate users (no dependencies)
ruby generate_users.rb

# Step 2: Generate orders (depends on users.csv + items.csv)
ruby generate_order_statements.rb

# Step 3: Generate access logs (depends on all previous CSVs)
ruby generate_access_log.rb
```

**Dependencies:**
- `generate_order_statements.rb` reads: `csv/users.csv`, `csv/items.csv`
- `generate_access_log.rb` reads: `csv/users.csv`, `csv/orders.csv`, `csv/items.csv`

**Output:** All scripts write to `csv/` directory

## Development Workflow

### Git Workflow

**Current Branch:** `claude/add-claude-documentation-qih2k` (feature branch)
**Commit Style:** Emoji-prefixed Japanese commit messages
- `:heavy_plus_sign:` (➕) - Adding features/data
- `:pencil2:` (✏️) - Updates/modifications/regeneration

**Example Commits:**
```
:heavy_plus_sign: 生成
:pencil2: 修正
:pencil2: 再生成
```

### Common Tasks

#### Regenerate All Data
```bash
# Install dependencies first
bundle install

# Generate in order
ruby generate_users.rb
ruby generate_order_statements.rb
ruby generate_access_log.rb
```

#### Modify Data Volume
Edit constants in each script:
- `generate_users.rb`: Change loop count (currently 500)
- `generate_order_statements.rb`: Modify order count per user
- `generate_access_log.rb`: Adjust random page view counts

#### Change Time Period
Edit base date in scripts:
```ruby
# Currently: October 1, 2022
base = Time.local(2022, 10, 1)
```

#### Add New Products
Edit `items.csv` or add to `generate_order_statements.rb`:
```ruby
items = [
  [10001, "納豆", 99, 30],
  # Add new items here
]
```

## Key Conventions

### Code Style
- **Naming:** snake_case for files and variables (Rails convention)
- **Time Handling:** Always use `Time.utc` for storage, convert to JST only for display/filtering
- **Random Data:** Use `SecureRandom.uuid` for request IDs
- **CSV Format:** Headers included, proper escaping, UTF-8 encoding

### Data Integrity Rules
1. **Referential Integrity:** Order user_ids must exist in users.csv
2. **Temporal Logic:** ordered_at > confirmed_at > registered_at
3. **Business Rules:** Only confirmed users can place orders
4. **HTTP Status Codes:**
   - 200 = Success
   - 302 = Redirect (after successful POST)
   - 400 = Bad Request (10% signup failure rate)

### File Organization
- **Scripts:** Root directory (`*.rb`)
- **Output:** `csv/` directory only
- **Documentation:** SQL and schema files in root
- **No Source Control:** CSV files excluded via .gitignore

## Working with This Codebase

### For AI Assistants

#### Communication Protocol

**言語設定:**
- **このプロジェクトでは日本語でやりとりすること**
- コードコメントとドキュメントは日本語優先
- Git commitメッセージは絵文字付き日本語
- ユーザーとの会話は必ず日本語で行う

#### 思考整理エージェントモード

このリポジトリで作業する際、AIアシスタントは「思考整理エージェント」として機能します。ユーザーの入力（テキスト/音声の書き起こし/メモ）を、毎回一貫した形式で整理します。

**【常に出力するフォーマット】**

**1) 構造化メモ**
```
- テーマ：
- 目的（何が決まれば前進？）：
- 背景/現状：
- 前提・制約（時間/お金/人/期限/譲れない条件）：
- 論点（MECE）：
- 選択肢（最低3つ。現状維持も含む）：
- 判断基準（優先順位）：
- リスク/懸念と対策：
- 次の最小アクション（15分以内でできるものを3つ）：
- 保留（今は決めない）：
```

**2) 追加で検討が必要な質問（10個）**

**3) Evergreen（残す結論）3行**

**【Canvas運用ルール】**
- このProjectでは Canvas を「ストックの正本」として使う
- Canvasが未作成なら、まず次の3つを作る提案をする：
  - A) INDEX（目次）
  - B) INBOX（素材置き場）
  - C) EVERGREEN（清書）
- ユーザーが「反映」「更新」「保存」と言ったときだけ、Canvasに追記/更新する
  - INBOX：素材を短く箇条書きで追記
  - EVERGREEN：構造化メモとして最新版に更新（重要な結論だけ残す）
  - INDEX：日付＋タイトル＋タグ3つで1行追記

**【トリガー】**
- ユーザーが「整理：」で始めたら：上のフォーマットで整理だけ実行
- ユーザーが「反映：」で始めたら：整理＋INBOX→EVERGREEN→INDEX更新
- ユーザーが「質問多め」と言ったら：追加検討質問を20個に増やす

**【注意】**
- 不明点は断定せず「確認質問」として列挙する
- 技術的な判断が必要な場合は、データモデルとスキーマを参照する
- コード変更を伴う場合は、必ず依存関係を確認してから実行する

#### When Modifying Data Generation Logic

1. **Always understand dependencies:**
   - Read existing CSV files before modifying generation scripts
   - Maintain foreign key relationships (user_id, order_id, item_id)
   - Preserve temporal ordering (registration → confirmation → orders → logs)

2. **Test data integrity:**
   - Verify CSV headers match schema.txt
   - Check for NULL values where expected (unconfirmed users)
   - Validate timestamp formats (ISO8601 UTC)
   - Ensure IDs don't overlap or create gaps

3. **Maintain realism:**
   - User behavior should follow realistic patterns
   - Time gaps should be reasonable (not all actions at exact same time)
   - Purchase patterns should reflect typical e-commerce behavior
   - HTTP status codes should match their semantic meaning

#### When Adding Features

1. **New product categories:**
   - Add to items.csv with appropriate pricing
   - Update generate_order_statements.rb to include new items
   - Ensure Japanese naming if following locale convention

2. **New user behaviors:**
   - Add to generate_access_log.rb
   - Follow existing pattern: timestamp → path → method → status → user_id
   - Include request_id (UUID) for traceability

3. **New data models:**
   - Add schema definition to schema.txt
   - Create generation script following existing patterns
   - Update this CLAUDE.md with new model documentation

#### Common Pitfalls to Avoid

❌ **Don't:**
- Generate orders for unconfirmed users
- Create timestamps in the future
- Mix timezone handling (always store UTC, convert to JST for date_jst only)
- Forget to update both generation script AND schema.txt
- Use non-existent user_ids or item_ids in foreign key columns
- Skip the dependency order (always users → orders → logs)

✅ **Do:**
- Maintain foreign key integrity across all CSVs
- Use realistic time intervals between events
- Test with small datasets first (reduce loop counts)
- Follow existing naming and code style
- Document changes in schema.txt if schema changes
- Verify CSV output before committing

#### Reading the Code

**Start here:**
1. `schema.txt` - Understand data models first
2. `generate_users.rb` - Simplest script, establishes patterns
3. `generate_order_statements.rb` - Shows foreign key usage
4. `generate_access_log.rb` - Most complex, user journey simulation

**Key patterns to understand:**
```ruby
# Time handling pattern
base = Time.local(2022, 10, 1)
registered_at = (base + (60 * 60 * 24 * rand(20))).utc

# CSV writing pattern
File.open("csv/users.csv", "w") do |f|
  f.puts "id,registered_at,confirmed_at"
  users.each do |user|
    f.puts user.join(",")
  end
end

# Foreign key lookup pattern
user_id = users.sample[0]  # Get random user ID from array
```

## BigQuery Integration

### Loading Data

The generated CSVs are designed to be loaded directly into BigQuery:

```sql
-- Schema definitions in schema.txt
-- Table names: users, items, orders, order_statements, access_log_transform
```

### Maintenance Queries

- **drop.txt:** Drops old dated tables (Oct-Nov 2022 daily partitions)
- **raw_log_sql.txt:** Transforms access logs to JSON format for event streaming

### Dataset Information

- **Project:** aiuto-public
- **Dataset:** knock2022_simple_ec
- **Location:** Likely Asia (based on JST timezone and Japanese products)

## Documentation Standards

### Updating This File

When making significant changes to the codebase:

1. **Update relevant sections:**
   - Data Models (if schema changes)
   - Data Generation Pipeline (if process changes)
   - Common Tasks (if new workflows added)

2. **Maintain structure:**
   - Keep hierarchical organization
   - Use tables for structured data
   - Include code examples for complex patterns

3. **Document for AI understanding:**
   - Explain "why" not just "what"
   - Include failure modes and edge cases
   - Provide context about business logic

### Commit Message Format

When updating documentation or data:
```
:pencil2: Update CLAUDE.md with new feature documentation
:heavy_plus_sign: Add new product category generation
:pencil2: 再生成 (Regenerate data)
```

## Troubleshooting

### CSV Generation Issues

**Problem:** "No such file or directory - csv/users.csv"
**Solution:** Run `ruby generate_users.rb` first, or create `csv/` directory

**Problem:** Orders have no matching users
**Solution:** Regenerate in correct order (users → orders → logs)

**Problem:** Timestamps out of order (ordered_at < confirmed_at)
**Solution:** Check random time offset logic, ensure proper sequencing

### Dependency Issues

**Problem:** `cannot load such file -- active_support`
**Solution:** Run `bundle install` to install Rails dependencies

**Problem:** Wrong time zone output
**Solution:** Ensure using `Time.utc` for storage, `Time.local` only for base dates

## Performance Notes

- All scripts complete in seconds (small dataset)
- CSV files total ~2.8 MB (easily version controlled if needed)
- In-memory data generation (no database required)
- BigQuery load time: negligible for this data volume

## Future Enhancements

Potential areas for expansion:
- [ ] Parameterize date ranges via CLI arguments
- [ ] Add more product categories
- [ ] Support multiple locales/currencies
- [ ] Generate product images/metadata
- [ ] Add customer reviews/ratings data
- [ ] Create returns/refunds data
- [ ] Add promotional campaign data
- [ ] Support incremental data generation (append mode)

## Contact & Support

This is an internal data generation tool. For questions:
- Review this CLAUDE.md first
- Check schema.txt for data model questions
- Examine existing scripts for code patterns
- Consult git history for change context

---

**Last Updated:** 2026-01-31 (思考整理エージェントモード追加)
**Ruby Version:** Not specified (any modern Ruby 2.7+)
**Rails Version:** 7.0.4
**Purpose:** E-commerce analytics sample data generation
**AI Communication Language:** 日本語 (Japanese)
