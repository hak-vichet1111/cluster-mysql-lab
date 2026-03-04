# MySQL Primary-Replica Replication with Docker

This project sets up a MySQL Primary-Replica replication cluster using Docker Compose. It includes two MySQL 8.0 instances:
- **Primary**: The source database where writes occur.
- **Replica**: The replica database that replicates data from the primary.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed on your machine.
- [Docker Compose](https://docs.docker.com/compose/install/) installed.

## Project Structure

```
.
├── docker-compose.yml    # Docker Compose configuration
├── primary/
│   └── my.cnf            # Configuration for Primary (server-id=1, log_bin enabled)
├── replica/
│   └── my.cnf            # Configuration for Replica (server-id=2, relay-log enabled)
└── README.md             # This file
```

## Getting Started

1.  **Start the containers:**

    ```bash
    docker-compose up -d
    ```

    This will start two containers: `mysql-primary` (port 3306) and `mysql-replica` (port 3307).

2.  **Verify containers are running:**

    ```bash
    docker ps
    ```

## Setting Up Replication

Follow these steps to configure replication between the Primary and Replica.

### Step 1: Configure the Primary

1.  Access the Primary container:

    ```bash
    docker exec -it mysql-primary mysql -uroot -prootpass
    ```

2.  Create a replication user:

    ```sql
    CREATE USER 'replica'@'%' IDENTIFIED WITH mysql_native_password BY 'replica_pass';
    GRANT REPLICATION SLAVE ON *.* TO 'replica'@'%';
    FLUSH PRIVILEGES;
    ```

3.  Check the binary log status:

    ```sql
    SHOW MASTER STATUS;
    SHOW BINARY LOG STATUS;
    ```
    *(Note: In newer MySQL versions, you might need to use `SHOW BINARY LOG STATUS` or check the specific log file details)*

    **Note down the `File` and `Position` values.** You will need these for the next step.
    *Example output:*
    ```
    +------------------+----------+--------------+------------------+-------------------+
    | File             | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set |
    +------------------+----------+--------------+------------------+-------------------+
    | mysql-bin.000001 |      157 |              |                  |                   |
    +------------------+----------+--------------+------------------+-------------------+
    ```

4.  Exit the Primary shell:
    ```sql
    EXIT;
    ```

### Step 2: Configure the Replica

1.  Access the Replica container:

    ```bash
    docker exec -it mysql-replica mysql -uroot -prootpass
    ```

2.  Stop the replica thread (if running):

    ```sql
    STOP REPLICA;
    ```

3.  Configure the replication source (replace `LOG_FILE` and `LOG_POS` with values from Step 1):

    ```sql
    CHANGE REPLICATION SOURCE TO
      SOURCE_HOST='mysql-primary',
      SOURCE_USER='replica',
      SOURCE_PASSWORD='replica_pass',
      SOURCE_LOG_FILE='mysql-bin.000001', -- Replace with your File
      SOURCE_LOG_POS=157;                 -- Replace with your Position
    ```

4.  Start the replica:

    ```sql
    START REPLICA;
    ```

5.  Check the replication status:

    ```sql
    SHOW REPLICA STATUS\G
    ```

    Look for:
    - `Slave_IO_Running: Yes`
    - `Slave_SQL_Running: Yes`

## Useful Commands

- **Stop all containers:**
  ```bash
  docker-compose down
  ```

- **Stop containers and remove volumes (resets data):**
  ```bash
  docker-compose down -v
  ```

- **Restart a specific container:**
  ```bash
  docker restart mysql-primary
  # or
  docker restart mysql-replica
  ```

- **Check logs:**
  ```bash
  docker logs mysql-primary
  docker logs mysql-replica
  ```

## Configuration Details

- **Primary (`primary/my.cnf`)**:
  - `server-id=1`: Unique ID for the primary server.
  - `log_bin=mysql-bin`: Enables binary logging (required for replication).

- **Replica (`replica/my.cnf`)**:
  - `server-id=2`: Unique ID for the replica server.
  - `relay-log=mysql-relay-bin`: Enables relay logs.
