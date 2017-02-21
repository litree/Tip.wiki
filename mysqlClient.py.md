```
import pyhs2
import pymysql.cursors
import logging

class HiveClient:
    def __init__(self,db_host,port,user,password,database='spark',authMechanism='PLAIN'):
        self.conn = pyhs2.connect(host = db_host,port = port, authMechanism = authMechanism, user = user, password = password, database = database)
    def query(self,sql):
        with self.conn.cursor() as cur:
            cur.execute(sql)
            return cur.fetch()


class MysqlClient:
	def __init__(self,db_host,port,user,password,charset = 'utf8',database='realtime_reporting',cursorclass=pymysql.cursors.DictCursor):
		self.conn = pymysql.connect(host=db_host,port=port,
                             user=user,
                             passwd=password,
                             db=database,
                             charset=charset,
                             cursorclass=cursorclass)
	def query(self,sql):
		with self.conn.cursor() as cur:
			cur.execute(sql)
			return cur.fetchall()
	def execute(self,sql,data):
		with self.conn.cursor() as cur:
			cur.execute(sql,data)
		cur.commit()
	def batchInsert(self,sql,data):
		with self.conn.cursor() as cur:
			cur.executemany(sql,data)
		cur.commit()
```