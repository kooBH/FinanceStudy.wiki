# Install 
https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/

1. Import the public key used by the package management system  
이 패키지는 키를 받아서 인증을 해줘야하는 듯. 
```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 9DA31620334BD75D9DCB49F368818C72E52529D4
```

2. reate a list file for MongoDB.
+ buntu 16.4 용
+ 다른 버전은 명령이 다름
```
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/4.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.0.list
```

3.
```
sudo apt-get update
```

4. 

```
sudo apt-get install -y mongodb-org
```

# Run
1. start
```
sudo service mongod start
```

+ 27017 : 기본 포트

3. stop
```
sudo service mongod stop
```

4. restart
```
sudo service mongod restart
```

5. mongo
+ 별다른 조작없이 로컬 머신의 기본 포트로 MongoDB 접속
```
mongo
```