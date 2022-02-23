//Database Creation

CREATE DATABASE meter_readings
;

//Meter Readings Table

CREATE TABLE meter_readings( 
accountID INT(4) NOT NULL,  
meterReadingDateTime TIMESTAMP, 
meterValue CHAR(5), id CHAR(36),
FOREIGN KEY (accountID) REFERENCES accounts(accountID));

//Accounts Table with seed data

CREATE TABLE accounts(
accountID INT(4) NOT NULL UNIQUE,
firstname VARCHAR(20) NOT NULL,
lastname VARCHAR(20) NOT NULL,
PRIMARY KEY (accountID));

INSERT INTO accounts (accountID,firstname,lastname) VALUES  ('1234','Freya','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('1239','Noddy','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('1240','Archie','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('1241','Lara','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES('1242','Tim','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('1243','Graham','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('1244','Tony','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('1245','Neville','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('1246','Jo','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('1247','Jim','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('1248','Pam','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('2233','Barry','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('2344','Tommy','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('2345','Jerry','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('2346','Ollie','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('2347','Tara','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('2348','Tammy','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('2349','Simon','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('2350','Colin','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('2351','Gladys','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('2352','Greg','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('2353','Tony','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('2355','Arthur','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('2356','Craig','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('4534','JOSH','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('6776','Laura','Test');
INSERT INTO accounts (accountID,firstname,lastname) VALUES ('8766','Sally','Test');
