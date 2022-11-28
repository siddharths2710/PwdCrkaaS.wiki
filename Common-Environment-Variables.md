# Tables:

- Input Table

```
User_Inputs = db.Table(
    'user_inputs', meta,
    db.Column('userId', db.String, primary_key=True, nullable=False),
    db.Column('crackingMode', db.String, nullable=False),
    db.Column('hashFile', db.String, nullable=False),
    db.Column('wordlistFile', db.String),
    db.Column('hashType', server_default='crypt'),
    db.Column('status', db.String, server_default='pending') #Enum of pending, progress and done
)
```

- Output Table

```
Password_Outputs = db.Table(
    'password_outputs', meta,
    db.Column('userId', db.String, primary_key=True, nullable=False),
    db.Column('hash', db.String, primary_key=True, nullable=False),
    db.Column('password', db.String, nullable=False),
    db.Column('hash_type', db.String, primary_key=True, nullable=False),
    db.Column('salt', db.String)
)
```

#Shared ENVs
### Components
- Redis Queues: `WORK_KEY, TERMINATE_KEY = "toWorker", 'toTerminate'`
- Buckets
```
INPUT_BUCKET_NAME = os.getenv('INPUT_BUCKET') or 'input-bucket'
WORDLIST_BUCKET_NAME = os.getenv('WORDLIST_BUCKET') or 'wordlist-bucket'
```

### Services
- Redis
```
REDIS_HOST, REDIS_PORT = os.getenv("REDIS_HOST") or "localhost", int(os.getenv("REDIS_PORT") or "6379")
```
- MinIO
```
MINIO_HOST, MINIO_PORT = os.getenv("MINIO_HOST") or "localhost", int(os.getenv("MINIO_PORT") or "9000")
MINIO_USER, MINIO_PWD = os.getenv('MINIO_USER') or "rootuser", os.getenv('MINIO_PWD') or "rootpass123"
```
- MySQL
```
# More on https://towardsdatascience.com/sqlalchemy-python-tutorial-79a577141a91
import sqlalchemy as db
MYSQL_DB = os.getenv('MYSQL_DB') or 'foo'
MYSQL_URI = os.getenv('MYSQL_URI') or 'localhost'
MYSQL_USER = os.getenv('MYSQL_USER') or 'scott'
MYSQL_PWD = os.getenv('MYSQL_PWD') or 'tiger'
db_engine = db.create_engine(f"mysql://{MYSQL_USER}:{MYSQL_PWD}@{MYSQL_URI}/{MYSQL_DB}")
db_connection = db_engine.connect()
```
