## Oracle 23c Free Image

```
demosarath00@oracle:~$ docker pull container-registry.oracle.com/database/free:latest
demosarath00@oracle:~$ docker images
REPOSITORY TAG IMAGE ID CREATED SIZE
container-registry.oracle.com/database/free latest e1ff84cf03ed 4 months ago 9.45GB
demosarath00@oracle:~$ docker run -d --name oracle-demo -p 1521:1521 -e ORACLE_PWD="admin123" container-registry.oracle.com/database/free
4fa246742699319e0615f2715d0887afae7eb231f675bfc8d55fe872a628cc25
demosarath00@oracle:~$ docker ps -a
CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES
4fa246742699 container-registry.oracle.com/database/free "/bin/bash -c $ORACL…" 32 seconds ago Up 31 seconds (health: starting) 0.0.0.0:1521->1521/tcp, :::1521->1521/tcp oracle-demo
```

## GFS Import Error

```
demosarath00@oracle:~$ docker cp wave1_md_export.zip oracle-demo:/tmp/
Successfully copied 269MB to oracle-demo://home/oracle/
demosarath00@oracle:~$ docker exec -it oracle-demo bash
bash-4.4$ pwd
/home/oracle
bash-4.4$ unzip wave1_md_export.zip
Archive: wave1_md_export.zip
 creating: wave1_md_export/
 inflating: wave1_md_export/METADATAONLY-ENTP-schemas.exp.log
 inflating: wave1_md_export/METADATAONLY-OT1P-schemas.exp.log
 inflating: wave1_md_export/METADATAONLY-ENTP-schemas_03.dmp
 inflating: wave1_md_export/METADATAONLY-ENTP-schemas_02.dmp
 inflating: wave1_md_export/METADATAONLY-OT1P-schemas_04.dmp
 inflating: wave1_md_export/METADATAONLY-ENTP-schemas_01.dmp
 inflating: wave1_md_export/METADATAONLY-OT1P-schemas_01.dmp
 inflating: wave1_md_export/METADATAONLY-ENTP-schemas_04.dmp
 inflating: wave1_md_export/METADATAONLY-OT1P-schemas_03.dmp
 inflating: wave1_md_export/METADATAONLY-OT1P-schemas_02.dmp
bash-4.4$ sqlplus sys as sysdba

SQL*Plus: Release 23.0.0.0.0 - for Oracle Cloud and Engineered Systems on Sat Dec 21 17:48:07 2024
Version 23.5.0.24.07

Copyright (c) 1982, 2024, Oracle. All rights reserved.

Enter password:

Connected to:
Oracle Database 23ai Free Release 23.0.0.0.0 - Develop, Learn, and Run for Free
Version 23.5.0.24.07

SQL> CREATE OR REPLACE DIRECTORY dump_dir AS '/home/oracle/wave1_md_export';

Directory created.

SQL> GRANT READ, WRITE ON DIRECTORY dump_dir TO PUBLIC;

Grant succeeded.

SQL> SELECT * FROM dba_directories WHERE directory_name = 'DUMP_DIR';

OWNER

DIRECTORY_NAME

DIRECTORY_PATH

ORIGIN_CON_ID

SYS
DUMP_DIR
/home/oracle/wave1_md_export
 1

SQL> exit;

bash-4.4$ impdp DIRECTORY=dump_dir DUMPFILE=METADATAONLY-ENTP-schemas_01.dmp,METADATAONLY-ENTP-schemas_02.dmp,METADATAONLY-ENTP-schemas_03.dmp,METADATAONLY-ENTP-schemas_04.dmp LOGFILE=import_METADATAONLY-ENTP.log VERSION=19.22.0.0.0

Import: Release 23.0.0.0.0 - for Oracle Cloud and Engineered Systems on Sat Dec 21 17:56:21 2024
Version 23.5.0.24.07

Copyright (c) 1982, 2024, Oracle and/or its affiliates. All rights reserved.

Username: / as sysdba

Connected to: Oracle Database 23ai Free Release 23.0.0.0.0 - Develop, Learn, and Run for Free
ORA-39002: invalid operation
ORA-31694: master table "SYS"."SYS_IMPORT_FULL_01" failed to load/unload
ORA-02354: error in exporting/importing data
ORA-39840: A data load operation has detected data stream format error 3000.

bash-4.4$ impdp DIRECTORY=dump_dir DUMPFILE=METADATAONLY-OT1P-schemas_01.dmp,METADATAONLY-OT1P-schemas_02.dmp,METADATAONLY-OT1P-schemas_03.dmp,METADATAONLY-OT1P-schemas_04.dmp LOGFILE=import_METADATAONLY-OT1P.log VERSION=19.22.0.0.0
```

# Oracle 21.3 Version

[GitHub - steveswinsburg/oracle21c-docker: A docker container for running Oracle 21c](https://github.com/steveswinsburg/oracle21c-docker?tab=readme-ov-file)
[GitHub - oracle/docker-images: Official source of container configurations, images, and examples for Oracle products and projects](https://github.com/oracle/docker-images?tab=readme-ov-file)

```
gcloud compute ssh --zone "us-central1-c" "oracle" --project "smart-axe-445415-n7"

docker run \
--name oracle21c \
-p 1521:1521 -p 5500:5500 \
-e ORACLE_PDB=ORCL \
-e ORACLE_PWD=admin123 \
-e INIT_SGA_SIZE=3000 \
-e INIT_PGA_SIZE=1000 \
-v /opt/oracle/oradata \
-d \
oracle/database:21.3.0-ee

docker logs -f d5a6a4db8763

docker cp oracle.zip 2c18ac1cc812:/home/oracle
docker exec -it oracle21c bash
unzip oracle.zip
cd oracle
sqlplus / as sysdba
alter session set container=ORCL;
select sys_context('userenv','con_name') from dual;
```

##### Data Sources

[aws-database-migration-samples/oracle/sampledb/v1/README.md at master · aws-samples/aws-database-migration-samples · GitHub](https://github.com/aws-samples/aws-database-migration-samples/blob/master/oracle/sampledb/v1/README.md)

[GitHub - artofbi/Oracle-AdventureWorks: This is a Microsoft to Oracle port of the well known AdventureWorks database. I originally posted this logic in an Oracle Technology Network article on Essbase Studio. I am placing it here at github merely for redundancy as Oracle&#39;s OTN links continue to be moved without proper redirect or notice.](https://github.com/artofbi/Oracle-AdventureWorks)

# Postgres

```
docker run --name postgres -p 5432:5432 -e POSTGRES_PASSWORD=admin123 -d postgres
```

# Ora2PG Install

[GitHub - darold/ora2pg: Ora2Pg is a free tool used to migrate an Oracle database to a PostgreSQL compatible schema. It connects your Oracle database, scan it automatically and extracts its structure or data, it then generates SQL scripts that you can load into PostgreSQL.](https://github.com/darold/ora2pg)

##### Docker Image (No Exec IT bash)

[GitHub - Guy-Incognito/ora2pg: Dockerfile for ora2pg Oracle to PostgreSQL migration tool](https://github.com/Guy-Incognito/ora2pg)

```
wget https://github.com/Guy-Incognito/ora2pg/archive/refs/tags/24.3.zip
unzip 24.3.zip
cd ora2pg-24.3/
docker build . -t ora2pg
docker rm ora2pg
docker run \
    --name ora2pg \
    --rm \
    -it \
    --network="host" \
    -v /home/smks/ora2pg-24.3/config:/config \
    -v /home/smks/ora2pg-24.3/data:/data \
    ora2pg  
```

#### Alternative Direct

```
sudo apt update
sudo apt install -y perl libdbi-perl libdbd-pg-perl libxml-simple-perl \
                    libnet-ssleay-perl libsoap-lite-perl libfile-slurp-perl \
                    libjson-perl libyaml-perl libdatetime-perl \
                    libio-socket-ssl-perl libterm-readkey-perl
git clone https://github.com/darold/ora2pg.git
cd ora2pg
perl Makefile.PL
make
sudo make install
ora2pg --version

!!!!!! Did not work well
```

# RealDiff

```
conda activate tools
pip install reladiff
```

[Unable to install on Ubuntu 24.04 LTS due to missing dependency - #9 by cmccullough - Support - Local Community](https://community.localwp.com/t/unable-to-install-on-ubuntu-24-04-lts-due-to-missing-dependency/43709/9)

```
#Download libtinfo5_6.4-2_amd64 and then install the package:
curl -O http://launchpadlibrarian.net/648013231/libtinfo5_6.4-2_amd64.deb
sudo dpkg -i libtinfo5_6.4-2_amd64.deb

#Download libncurses5_6.4-2_amd64 and install the package:
curl -O http://launchpadlibrarian.net/648013227/libncurses5_6.4-2_amd64.deb
sudo dpkg -i libncurses5_6.4-2_amd64.deb

#Download libaio1_0.3.113-4_amd64 and install the package:
curl -O http://launchpadlibrarian.net/646633572/libaio1_0.3.113-4_amd64.deb
sudo dpkg -i libaio1_0.3.113-4_amd64.deb

#Manually install libnss3-tools
sudo apt install libnss3-tools
```

[cx_Oracle - Python Interface for Oracle Database](https://oracle.github.io/python-cx_Oracle/)

```
sudo apt update
sudo apt install -y build-essential
sudo apt install -y python3-dev
```