The following data models are created during the initialization of database.

**Users**

```
CREATE TABLE identity.users (
    id uuid PRIMARY KEY,
    claims frozen<list<frozen<simplifiedclaim>>>,
    email text,
    emailconfirmationtime timestamp,
    lockout frozen<lockoutinfo>,
    logins frozen<list<frozen<logininfo>>>,
    normalizedemail text,
    normalizedusername text,
    passwordhash text,
    phone frozen<phoneinfo>,
    roles list<text>,
    securitystamp text,
    username text,
    usestwofactorauthentication boolean
);
CREATE INDEX users_roles_idx ON identity.users (values(roles));

CREATE MATERIALIZED VIEW identity.users_by_username AS
    SELECT *
    FROM identity.users
    WHERE normalizedusername IS NOT NULL
    PRIMARY KEY (normalizedusername, id)
    WITH CLUSTERING ORDER BY (id ASC);

CREATE MATERIALIZED VIEW identity.users_by_email AS
    SELECT *
    FROM identity.users
    WHERE normalizedemail IS NOT NULL
    PRIMARY KEY (normalizedemail, id)
    WITH CLUSTERING ORDER BY (id ASC);
```

**Roles**
```
CREATE TABLE identity.roles (
    id uuid PRIMARY KEY,
    name text,
    normalizedname text
);

CREATE MATERIALIZED VIEW identity.roles_by_name AS
    SELECT *
    FROM identity.roles
    WHERE normalizedname IS NOT NULL
    PRIMARY KEY (normalizedname, id)
    WITH CLUSTERING ORDER BY (id ASC);

```