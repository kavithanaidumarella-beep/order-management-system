
 PROJECT OVERVIEW
This project is an Online Order Management System designed using MySQL.
It manages:
 Items (products with stock and price)
 Customers (customer details)
 Orders (order tracking)
 Automation using Triggers
 Analysis using Views and Queries
 Reusable logic using Stored Procedures

Key Features:

Automatically reduces stock when an order is placed (Trigger)
Easy customer insertion (Procedure)
Easy order insertion (Procedure)
Revenue calculation using View
Top-selling item analysis using JOIN + GROUP BY

 STEP 1: TABLE CREATION

CREATE TABLE items(
    item_id INT PRIMARY KEY,
    item_name VARCHAR(30),
    price INT,
    stock INT
);

CREATE TABLE customer_details(
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(50),
    number BIGINT,
    address TEXT
);

CREATE TABLE order_details(
    order_id INT PRIMARY KEY,
    item_id INT,
    customer_id INT,
    ordered_date DATE,
    delivered_date DATE,
    pieces_purchase INT,
    FOREIGN KEY (item_id) REFERENCES items(item_id),
    FOREIGN KEY (customer_id) REFERENCES customer_details(customer_id)
);
 STEP 2: INSERT DATA (ITEMS)

INSERT INTO items VALUES(2001, 'Samsung Galaxy M14', 14999, 18);
INSERT INTO items VALUES(2002, 'Apple iPhone 15', 79999, 6);
INSERT INTO items VALUES(2003, 'HP Pavilion Laptop', 62999, 10);
INSERT INTO items VALUES(2004, 'Boat Rockerz Headphones', 1499, 35);
INSERT INTO items VALUES(2005, 'Logitech Wireless Mouse', 799, 40);
INSERT INTO items VALUES(2006, 'Dell Keyboard', 1299, 25);
INSERT INTO items VALUES(2007, 'Sony Smart TV 43 Inch', 38999, 7);
INSERT INTO items VALUES(2008, 'Mi Power Bank 20000mAh', 1899, 22);
INSERT INTO items VALUES(2009, 'Canon DSLR Camera', 54999, 5);
INSERT INTO items VALUES(2010, 'Noise Smart Watch', 2499, 28);



 STEP 4: TRIGGER (AUTO STOCK UPDATE)
 When an order is placed → stock automatically reduces

DELIMITER $$

CREATE TRIGGER tr
AFTER INSERT ON order_details
FOR EACH ROW
BEGIN
    DECLARE pieces INT;

    SET pieces = NEW.pieces_purchase;

    UPDATE items
    SET stock = stock - pieces
    WHERE item_id = NEW.item_id;
END $$

DELIMITER ;


STEP 5: STORED PROCEDURE (ADD CUSTOMER)

DELIMITER $$

CREATE PROCEDURE add_customer_details(
    IN customer_id INT,
    IN customer_name VARCHAR(50),
    IN number BIGINT,
    IN address TEXT
)
BEGIN
    INSERT INTO customer_details
    VALUES (customer_id, customer_name, number, address);
END $$

DELIMITER ;
 

CALL add_customer_details(
    211,
    'Akhil Varma',
    '9867543210',
    '22-7-14, KPHB Colony, Kukatpally, Hyderabad, Telangana'
);

STEP 6: STORED PROCEDURE (ADD ORDER)

DELIMITER $$

CREATE PROCEDURE add_order_details(
    IN order_id INT,
    IN item_id INT,
    IN customer_id INT,
    IN ordered_date DATE,
    IN delivered_date DATE,
    IN pieces INT
)
BEGIN
    INSERT INTO order_details
    VALUES (order_id, item_id, customer_id, ordered_date, delivered_date, pieces);
END $$

DELIMITER ;


CALL add_order_details(
    5016,
    2008,
    205,
    '2026-05-20',
    '2026-05-25',
    2
);
 STEP 7: TOP SELLING ITEM QUERY

SELECT i.item_name,
       SUM(o.pieces_purchase) AS total_count
FROM order_details o
JOIN items i ON i.item_id = o.item_id
GROUP BY o.item_id
ORDER BY total_count DESC
LIMIT 1;

STEP 8: VIEW (REVENUE ANALYSIS)

CREATE VIEW revenue_view AS
SELECT 
    o.item_id,
    i.price,
    SUM(o.pieces_purchase) AS total
FROM order_details o
JOIN items i ON o.item_id = i.item_id
GROUP BY o.item_id;
SELECT sum(price* total) from order_details;