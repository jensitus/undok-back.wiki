#### close single case

```sql
UPDATE cases 
SET    status                  = 'CLOSED',
       end_date                = CURRENT_DATE, -- or e.g. DATE '2026-10-10'
       referred_to             = NULL,         -- or 'Arbeiterkammer'
       total_consultation_time = (SELECT SUM(c.required_time)
                               FROM   counselings c
                               WHERE  c.case_id = cases.id),
       updated_at              = now()
WHERE  id = '<case-uuid>'                    -- e.g. 0ea2cf2d-dc80-4daf-93fd-7cea571d3daa
    AND  status <> 'CLOSED'                  -- don't close twice
    AND  (start_date IS NULL OR start_date <= CURRENT_DATE)
RETURNING id, client_id, status, start_date, end_date, total_consultation_time;
```

#### get case ID 
(in case you only have the clientID)
```sql
SELECT id, start_date FROM cases WHERE client_id = '<client-uuid>' AND status = 'OPEN';
```

#### Reopen single case
```sql
UPDATE cases
SET    status                  = 'OPEN',
       end_date                = NULL,
       referred_to             = NULL,
       total_consultation_time = NULL,
       updated_at              = now()
WHERE  id = '<case-uuid>'
  AND  status = 'CLOSED'
  AND  NOT EXISTS (SELECT 1
                     FROM   cases o
                     WHERE  o.client_id = cases.client_id
                       AND  o.status = 'OPEN')
RETURNING id, client_id, status, start_date;
```

#### Close all open cases

```sql
-- Do it step by step or at once without COMMIT;

BEGIN;

-- 1. See what will be affected
SELECT count(*) FROM cases WHERE status = 'OPEN';

-- 2. Optional safety net: keep a copy of the cases before closing them
CREATE TABLE cases_backup_20261014 AS
SELECT * FROM cases WHERE status = 'OPEN';

-- 3. Close them all
UPDATE cases
SET    status                  = 'CLOSED',
	 end_date                = CURRENT_DATE,
	 total_consultation_time = (SELECT SUM(c.required_time)
								FROM   counselings c
								WHERE  c.case_id = cases.id),
	 updated_at              = now()
WHERE  status = 'OPEN'
AND  (start_date IS NULL OR start_date <= CURRENT_DATE);

-- check the "UPDATE n" count matches step 1, then:
COMMIT;   -- or ROLLBACK;
```

#### Rollback
```sql
-- To undo the whole run, use the backup table:
UPDATE cases c
SET    status = b.status, end_date = b.end_date,
	 total_consultation_time = b.total_consultation_time,
	 updated_at = now()
FROM   cases_backup_20261014 b
WHERE  c.id = b.id;
  
-- Once you no longer need it, drop it with 
DROP TABLE cases_backup_20261014;  
```

