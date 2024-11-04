use sqlserver;

CREATE TABLE Customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(255),
    phone_number VARCHAR(15),
    address VARCHAR(255)
);

CREATE TABLE Accounts(
    account_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT,
    account_type varchar(50),
    balance DECIMAL(10, 2) ,
    FOREIGN KEY (customer_id) REFERENCES Customers(customer_id)
);

![Screenshot (186)](https://github.com/user-attachments/assets/108508e7-f260-4c6f-baaa-c1fb88b7f7fb)


INSERT INTO Customers (customer_id, customer_name, phone_number, address) VALUES
(1, 'Dharanees', '9575338529', 'Velur'),
(2, 'Gopi', '93875734254', 'Ooty'),
(3, 'Jeeva', '7863583145', 'Dharamapuri'),
(4, 'Sabaris', '9483467323', 'Tanjore'),
(5, 'Tamil', '74625397442', 'Ooty'),
(6, 'Prathap', '8897567435', 'Trichy'),
(7, 'Vishnu', '9374259687', 'Trichy'),
(8, 'Kowshik', '9876354738', 'Kodumudi'),
(9, 'Vishak', '89476547325', 'Kodumudi'),
(10, 'Vishal', '8364627384', 'Ooty');

select * from Customers;

![Screenshot (187)](https://github.com/user-attachments/assets/b1afac30-a9db-4d62-b29e-9c537b967c85)

INSERT INTO Accounts (customer_id, account_type, balance) VALUES
(1, 'Savings', 15000.00),
(1, 'Checking', 75000.00),
(2, 'Savings', 20000.00),
(3, 'Checking', 30000.00),
(4, 'Loan', 50000.00),
(5, 'Savings', 12000.00),
(6, 'Checking', 85000.00),
(7, 'Savings', 22000.00),
(8, 'Loan', 15000.00),
(9, 'Checking', 50000.00),
(10, 'Savings', 18000.00);

select * from Accounts;

![Screenshot (188)](https://github.com/user-attachments/assets/f90b9816-251f-4425-84d3-b1f75a3b5339)

**LIMIT**

SELECT * FROM Accounts LIMIT 7;

![Screenshot (189)](https://github.com/user-attachments/assets/1cabff7a-2180-4ad3-804f-c7edd1955f65)

SELECT * FROM Customers LIMIT 5;

![Screenshot (190)](https://github.com/user-attachments/assets/2fed40cd-dc0b-45de-8025-9be7100d2f2c)

**LIKE**

SELECT * FROM Customers where customer_name LIKE '%s';

![Screenshot (191)](https://github.com/user-attachments/assets/7d8db622-d2d4-49e8-9a49-a5a4b1eb20f7)

SELECT * FROM Customers where customer_name LIKE '__a%';

![Screenshot (192)](https://github.com/user-attachments/assets/c1ecef25-3093-4406-84ad-00deebee9a17)

**IN**

SELECT * FROM Customers Where address IN ('Trichy','Tanjore');

![Screenshot (193)](https://github.com/user-attachments/assets/763f5791-466e-4f28-a964-807243847ffb)

**NOT IN**

SELECT * FROM Customers Where address NOT IN ('Ooty');

![Screenshot (194)](https://github.com/user-attachments/assets/5950c71f-1c82-465b-8ef7-57912e3997ce)

**DISTINCT**

select distinct account_type from Accounts;

![Screenshot (195)](https://github.com/user-attachments/assets/c8bc9f6a-18c3-4a05-b523-14d77cd170a8)

select distinct address from Customers;

![Screenshot (196)](https://github.com/user-attachments/assets/223e478c-6652-4ad8-be49-9e621c7c2810)

**ORDER BY**

select * from Customers order by customer_name;

![Screenshot (197)](https://github.com/user-attachments/assets/ce5ca8fa-297d-48ee-832f-3ac995fd7431)

select * from Accounts order by balance;

![Screenshot (198)](https://github.com/user-attachments/assets/8b675d93-7c45-4c7c-a46c-077c37b22b05)

select * from Accounts
order by (case account_type 
when 'Savings' then 1 
when 'Current' then 2 
else 100 end),balance desc;

![Screenshot (199)](https://github.com/user-attachments/assets/e67d7516-66b4-4fbb-b6ab-25e33b4586b4)

**AGGREGATE FUNCTIONS**

select count(*) Total_no_of_customers from Customers;

![Screenshot (200)](https://github.com/user-attachments/assets/ddd90502-0c0b-4310-a738-5fde13bde115)

select sum(balance) Sum_of_Savings from Accounts where account_type='Savings';

![Screenshot (201)](https://github.com/user-attachments/assets/51758d6e-497d-4ed9-b2f4-024408deba0c)

select min(balance) Minimum_Balance from Accounts;

![Screenshot (202)](https://github.com/user-attachments/assets/a62807f6-8946-43d7-92db-490334813ab5)

**STRING FUNCTIONS**

select LCASE (customer_name),address from Customers;

![Screenshot (203)](https://github.com/user-attachments/assets/169b5dc7-bfb9-4253-ac3b-992d6a98fa95)

select account_id,concat('RS.',balance)
from Accounts;

![Screenshot (204)](https://github.com/user-attachments/assets/d32ce53e-969c-4f1b-9067-8d24982c8f0d)

select customer_name,CHAR_LENGTH(customer_name)char_count from Customers;

![Screenshot (205)](https://github.com/user-attachments/assets/09b35bf1-353f-477d-9875-a6f956069354)

**DATE FUNCTIONS**

select now();

![Screenshot (206)](https://github.com/user-attachments/assets/16de969a-b6f5-4571-8a3c-5d57167873e9)

select date_add(curdate(),Interval 8 month)Date_after_eight_month;

![Screenshot (207)](https://github.com/user-attachments/assets/2b51b401-4852-4738-854a-c47daae7f109)

**GROPU BY**

SELECT a.account_type,AVG(a.balance) AS average_balance
FROM Accounts as a
GROUP BY a.account_type  
ORDER BY average_balance DESC; 

![Screenshot (208)](https://github.com/user-attachments/assets/d21de7d7-2b5b-4277-848a-04265a36041e)

SELECT c.customer_name,COUNT(a.account_id) AS number_of_accounts
FROM Customers AS c
LEFT JOIN Accounts AS a ON c.customer_id = a.customer_id
GROUP BY c.customer_id, c.customer_name
LIMIT 5;

![Screenshot (210)](https://github.com/user-attachments/assets/0930bb35-5ee6-4002-a80b-d630d3e7b427)

SELECT c.customer_name,SUM(a.balance) AS total_balance
FROM Customers AS c
JOIN Accounts AS a ON c.customer_id = a.customer_id
GROUP BY c.customer_id, c.customer_name  
HAVING SUM(a.balance) > 20000.00  
ORDER BY total_balance DESC; 

![Screenshot (211)](https://github.com/user-attachments/assets/3042b3d7-edbc-4c8f-8f19-5eb56460efd3)

SELECT c.customer_name,AVG(a.balance) AS average_balance
FROM Customers c
JOIN Accounts a ON c.customer_id = a.customer_id
GROUP BY c.customer_id, c.customer_name  
HAVING AVG(a.balance) < 15000.00  
ORDER BY average_balance ;  

![Screenshot (212)](https://github.com/user-attachments/assets/0ce2e071-6d83-4c51-a476-78aca17b7827)


**ADDING CONSTRAINTS**

alter table Customers modify customer_name varchar(255)not null; 
alter table Customers modify phone_number varchar(15) not null; 
describe Customers;

![Screenshot (213)](https://github.com/user-attachments/assets/0c7becbf-8852-46c6-84ce-0df93a73de9f)

alter table Accounts alter balance set default 0.00;
describe Accounts;

![Screenshot (214)](https://github.com/user-attachments/assets/988f578c-e193-48be-a852-96e1bfeb0fcf)

**INDEX**

CREATE INDEX idx_customer_name ON Customers(customer_name);
CREATE INDEX idx_balance ON Accounts(balance);
SHOW INDEX FROM Accounts;

![Screenshot (215)](https://github.com/user-attachments/assets/9253cb92-f81d-49f6-9c13-712c397b391d)

CREATE UNIQUE INDEX idx_unique_phone_number ON Customers(phone_number);
CREATE INDEX idx_foreign_customer_id ON Accounts(customer_id);
SHOW INDEX FROM Customers;

![Screenshot (216)](https://github.com/user-attachments/assets/d77151fd-93bf-4e22-a4fa-30ea93238ab0)

**ON DELETE CASCADE**
ALTER TABLE Accounts
ADD CONSTRAINT fk_Accounts_Customers
FOREIGN KEY (customer_id) REFERENCES Customers(customer_id) ON DELETE CASCADE;
delete from Accounts
where customer_id=3;
select * from Accounts;

![Screenshot (217)](https://github.com/user-attachments/assets/586fe75a-2810-4e4d-b0a4-1d502c918838)

**INNER JOIN**

SELECT c.customer_id,c.customer_name,c.phone_number,
a.account_id,a.account_type,a.balance
FROM Customers as c
INNER JOIN Accounts as a ON c.customer_id = a.customer_id;

![Screenshot (218)](https://github.com/user-attachments/assets/d2513ca5-c9a7-40fe-8523-70086aefbc7e)

**LEFT JOIN**

SELECT c.customer_id,c.customer_name,
a.account_id,a.account_type,a.balance
FROM Customers as c
LEFT JOIN Accounts as a ON c.customer_id = a.customer_id;

![Screenshot (219)](https://github.com/user-attachments/assets/1a55ee34-b5c5-44a7-a615-68accae08a89)

**OUTER JOIN**

SELECT c.customer_id,c.customer_name,
a.account_id,a.account_type,a.balance
FROM Customers as c
RIGHT JOIN Accounts as a ON c.customer_id = a.customer_id;

![Screenshot (220)](https://github.com/user-attachments/assets/448a3f02-1250-4db6-bdb3-2ec3ed006b9b)

**SUBQUERIES USING EXISTS**

SELECT a.account_id,a.customer_id,a.balance
FROM Accounts a
WHERE EXISTS (SELECT 1 FROM Customers AS c JOIN Accounts ac ON c.customer_id = ac.customer_id
WHERE c.customer_name = 'Gopi'
GROUP BY c.customer_id
HAVING a.balance > SUM(ac.balance)
);

![Screenshot (222)](https://github.com/user-attachments/assets/e2bc5595-3955-407c-9cf6-f44f4f8a5605)


**CREATING VIEWS**

CREATE VIEW HighBalanceAccounts As
SELECT a.account_id,a.customer_id,a.account_type,a.balance
FROM Accounts a
WHERE a.balance > 35000.00;

SELECT * FROM HighBalanceAccounts ;

![Screenshot (223)](https://github.com/user-attachments/assets/7516f06d-d3c7-470b-a14d-59677f2dd238)

CREATE VIEW CustomerTotalBalance AS
SELECT c.customer_id,c.customer_name,SUM(a.balance) AS total_balance
FROM Customers c
LEFT JOIN Accounts a ON c.customer_id = a.customer_id
GROUP BY c.customer_id, c.customer_name;

SELECT * FROM CustomerTotalBalance ;

![Screenshot (224)](https://github.com/user-attachments/assets/4ccc2523-7a9f-4061-9331-63c4049377a0)

























