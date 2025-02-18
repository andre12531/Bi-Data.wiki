*  кт1 
1)SELECT 
  first_name,
  last_name
FROM employees
WHERE commission_pct is not null and manager_id is null;
2) SELECT 
   first_name,
   phone_number,
   email
FROM
    Employees
WHERE job_id  not like ’S%’;
3)SELECT
    first_Name
FROM
    Employees
WHERE first_name like ‘___d’;
4)SELECT
    first_Name,
    last_Name
FROM
    Employees
WHERE
    phone_number LIKE '515%’;
5)SELECT
    first_Name,
    last_Name
FROM
    Employees
WHERE
    Salary + Commission_Pct  > 10000;
6)SELECT
   region_name
FROM
    regions
WHERE
    LENGTH(region_name) = 1;
7) SELECT
    *
FROM
    Orders
WHERE OrderDate like '1997%’;
8) SELECT
    *
FROM
    Orders
WHERE
    CustomerID BETWEEN 10 AND 30
    AND EmployeeID NOT BETWEEN 4 AND 10;
9) SELECT
    SupplierID
FROM
    Suppliers
WHERE  LENGTH(ContactName) > 5;

* КТ2
SELECT 
  t1.name, 
  SUM(t2.price) AS total_spent_flight
FROM passengers t1
JOIN fly_mapping t3 ON t1.id = t3.passenger_id
JOIN flying t2 ON t3.flying_id = t2.id
GROUP BY t1.id, t1.name
ORDER BY t1.name;
2)SELECT
t1.age_group,
ROUND(AVG(t2.flight_time),2) AS average_flight_time
FROM passengers t1
JOIN fly_mapping t3 ON t1.id = t3.passenger_id
JOIN flying t2 ON t3.flying_id = t2.id
GROUP BY t1.age_group
ORDER BY t1.age_group;
3)SELECT
t1.name,
COUNT(t2.flying_id) AS total_flight_count
FROM passengers t1
JOIN fly_mapping t2 ON t1.id = t2.passenger_id
GROUP BY t1.id, t1.name
HAVING COUNT(t2.flying_id) = (SELECT MAX(cnt)
FROM (SELECT COUNT(t2.flying_id) AS cnt
FROM fly_mapping t2
GROUP BY t2.passenger_id));
4)SELECT
t1.name,
COUNT(t2.flying_id) AS total_flight_count
FROM passengers t1
JOIN fly_mapping t2 ON t1.id = t2.passenger_id
GROUP BY t1.id, t1.name
HAVING COUNT(t2.flying_id) > (SELECT AVG(cnt)
FROM (SELECT COUNT(t2.flying_id) AS cnt
FROM fly_mapping t2
GROUP BY t2.passenger_id));
5)SELECT
t1.point_from,
t1.point_to,
COUNT(t2.flying_id) AS total_flight_count
FROM flying t1
JOIN fly_mapping t2 ON t1.id = t2.flying_id
GROUP BY t1.point_from, t1.point_to
ORDER BY total_flight_count ;

* КТ4

CREATE TABLE IF NOT EXISTS LOG (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    visit_date DATE,
    link VARCHAR(50),
    user_agent VARCHAR(200),
    ip_address VARCHAR(15)
);

-- Создание таблицы IP
CREATE TABLE IF NOT EXISTS IP (
    ip_address VARCHAR(15) PRIMARY KEY,
    region VARCHAR(30)
);

-- Вставка примеров данных в таблицу LOG
INSERT INTO LOG (visit_date, link, user_agent, ip_address) VALUES
('2023-10-01', 'example.com', 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/94.0.4606.61 Safari/537.36', '192.168.1.1'),
('2023-10-02', 'example.org', 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Firefox/93.0', '192.168.1.2');

-- Вставка примеров данных в таблицу IP
INSERT INTO IP (ip_address, region) VALUES
('192.168.1.1', 'Region1'),
('192.168.1.2', 'Region2');


CREATE TABLE IF NOT EXISTS XXXX_LOG (
    DT DATE,
    LINK VARCHAR(50),
    USER_AGENT VARCHAR(200),
    REGION VARCHAR(30)
);

-- Заполнение таблицы XXXX_LOG данными из LOG и IP
INSERT INTO XXXX_LOG (DT, LINK, USER_AGENT, REGION)
SELECT 
    L.visit_date AS DT,
    L.link AS LINK,
    L.user_agent AS USER_AGENT,
    I.region AS REGION
FROM 
    LOG AS L
JOIN 
    IP AS I ON L.ip_address = I.ip_address;


CREATE TABLE IF NOT EXISTS XXXX_LOG_REPORT (
    REGION VARCHAR(30),
    BROWSER VARCHAR(10)
);

-- Заполнение таблицы XXXX_LOG_REPORT данными
INSERT INTO XXXX_LOG_REPORT (REGION, BROWSER)
SELECT 
    REGION,
    CASE 
        WHEN USER_AGENT LIKE '%Chrome%' THEN 'Chrome'
        WHEN USER_AGENT LIKE '%Firefox%' THEN 'Firefox'
        WHEN USER_AGENT LIKE '%Safari%' THEN 'Safari'
        WHEN USER_AGENT LIKE '%Opera%' THEN 'Opera'
        WHEN USER_AGENT LIKE '%Edge%' THEN 'Edge'
        ELSE 'Other'
    END AS BROWSER
FROM 
    XXXX_LOG
GROUP BY 
    REGION, BROWSER
ORDER BY 
    REGION, COUNT(*) DESC;




* КТ5
CREATE TABLE ST.FATT1_SALARY_HIST AS
WITH RankedHistgroup AS (
SELECT
PERSON,
CLASS,
SALARY,
dt,
ROW_NUMBER() OVER (PARTITION BY PERSON ORDER BY dt) as rn
FROM DE.HISTGROUP
)
SELECT
PERSON,
CLASS,
SALARY,
dt AS EFFECTIVE_FROM,
LEAD(dt, 1, DATE '9999-12-31') OVER (PARTITION BY PERSON ORDER BY dt) - INTERVAL '1 day' AS EFFECTIVE_TO
FROM RankedHistgroup;
CREATE TABLE ST.fatt1_SALARY_LOG AS
SELECT
sp.dt AS PAYMENT_DT,
sp.person,
SUM(sp.payment) AS PAYMENT,
COALESCE(SUM(SUM(sp.payment)) OVER (PARTITION BY sp.person, EXTRACT(MONTH FROM sp.dt), EXTRACT(YEAR FROM sp.dt)), 0) AS MONTH_PAID,
(sh.SALARY - COALESCE(SUM(SUM(sp.payment)) OVER (PARTITION BY sp.person, EXTRACT(MONTH FROM sp.dt), EXTRACT(YEAR FROM sp.dt)), 0)) AS MONTH_REST
FROM
DE.SALARY_PAYMENTS sp
JOIN
ST.fatt_SALARY_HIST sh
ON
sp.PERSON = sh.PERSON
AND sp.dt >= sh.EFFECTIVE_FROM
AND sp.dt <= sh.EFFECTIVE_TO
GROUP BY
sp.dt, sp.person, sh.SALARY
ORDER BY
sp.dt, sp.person;


