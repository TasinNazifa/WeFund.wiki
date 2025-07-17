+-----------+        1        +-------------+       N        +------------+
|  Users    |---------------->| Campaigns   |<---------------| Donations  |
|-----------|   (optional)    |-------------|  campaign_id   |------------|
| id (PK)   |                 | id (PK)     |                | id (PK)    |
| full_name |                 | campaign_name|               | amount     |
| email     |                 | email        |               | method     |
| password  |                 | username     |               | created_at |
| created_at|                 | mobile       |               | category   |
+-----------+                 | category     |               | campaign_id|
                              | description  |               +------------+
                              | image        |
                              | created_at   |
                               +-------------+
