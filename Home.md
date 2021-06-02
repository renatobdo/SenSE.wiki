Welcome to the SenSE wiki!

**1) Comandos para execução via linha de comando:**

java -jar SenSE.jar -sensor 1000 -rep 1 -time 1800 -h tcp://177.104.61.126:1883 -sensorType lora -temp -netkey 9c698235533b8865900aee3558dfc47b -appkey b73485bb9c5e29a2c8b6a330f0bf2ed3 -mac 000000ffff001000 -devAddress 00fb0bc1

java -jar SenSE.jar -sensor 500 -rep 1 -time 1800 -h tcp://35.239.76.179:1883 -sensorType lora -temp -netkey 9c698235533b8865900aee3558dfc47b -appkey b73485bb9c5e29a2c8b6a330f0bf2ed3 -mac ce8ec93bdcac09ed -devAddress 00fb0bc1

**Com arquivo imput.csv na máquina virtual do google:**

java -jar SenSE.jar -sensor 1000 -rep 1 -time 9300 -h tcp://177.104.61.126 -sensorType lora -filename input.csv -netkey 9c698235533b8865900aee3558dfc47b -appkey b73485bb9c5e29a2c8b6a330f0bf2ed3 -mac 000000ffff001000 -devAddress 00fb0bc1

java -jar SenSE_2020_07.jar -sensor 500 -rep 1 -time 9300 -h 35.239.76.179:1883 -sensorType lora -filename input.csv -netkey 9c698235533b8865900aee3558dfc47b -appkey b73485bb9c5e29a2c8b6a330f0bf2ed3 -mac ce8ec93bdcac09ed -devAddress 00fb0bc1

**Com arquivo imput.csv na máquina local:** java -jar SenSE.jar -sensor 500 -rep 1 -time 9300 -h tcp://localhost:1883 -sensorType lora -filename input.csv -netkey 9c698235533b8865900aee3558dfc47b -appkey b73485bb9c5e29a2c8b6a330f0bf2ed3 -mac 1f916eefd459735b -devAddress 00fb0bc1

java -jar SenSE_2020_07.jar -sensor 500 -rep 1 -time 9300 -h localhost -sensorType lora -filename input.csv -netkey 9c698235533b8865900aee3558dfc47b -appkey b73485bb9c5e29a2c8b6a330f0bf2ed3 -mac 1f916eefd459735b -devAddress 00fb0bc1

**Comando para publicar no mosquitto na mão:** mosquitto_pub -h 177.104.61.126 -t application/1/device/0102030405060708/rx -m "{"applicationID":"1","applicationName":"application","deviceName":"device","devEUI":"0102030405060708","txInfo":{"frequency":868300000,"dr":1},"adr":false,"fCnt":0,"fPort":1,"data":"J3R8MTV8bXw2Ni4zMDAwMDN8dHN8MTYxNTk5Mjc2ODc3Myc="}"

**Comando para publicar no mosquitto da máquina virtual:** mosquitto_sub -t '#' -h 35.239.76.179

**Comando para publicar no mosquitto da máquina local:** mosquitto_sub -t '#'
mosquitto_sub -t '#' -h 177.104.61.126


**Comando para parar o mosquitto:** 
sudo service mosquitto stop 
sudo systemctl stop mosquitto.service 
service mosquitto status 
apt remove mosquitto 
nmap localhost

**Comando para parar os serviços no docker:**
dentro da pasta /home/dnredson/loracmov digitar o comando docker-compose stop
depois para subir os serviços digitar docker-compose up -d

**Executando o sense com 3 sensores:**
java -jar SenSE.jar -sensor 3 -rep 1 -time 1800 -h tcp://35.202.161.93:1883 -sensorType lora -temp -netkey 9c698235533b8865900aee3558c47b -appkey b73485bb9c5e29a2c8b6a330f0bf2ed3 -mac 000000ffff001000 -devAddress 00fb0bc1

**Periodicidade com o parâmetro -p e 6 sensores**
java -jar SenSE.jar -sensor 6 -rep 1 -time 180 -p 20 -h tcp://177.104.61.126:1883 -sensorType lora -temp -netkey 9c698235533b8865900aee3558dfc47b -appkey b73485bb9c5e29a2c8b6a330f0bf2ed3 -mac 000000ffff001000 -devAddress 00fb0bc1

**Periodicidade com o parâmetro -p e 50 sensores**
java -jar SenSE.jar -sensor 50 -rep 1 -time 180 p 20 -h tcp://177.104.61.126:1883 -sensorType lora -temp -netkey 9c698235533b8865900aee3558dfc47b -appkey b73485bb9c5e29a2c8b6a330f0bf2ed3 -mac 000000ffff001000 -devAddress 00fb0bc1

Mensagem que é publicada pelo SenSE e passa pelo ChirpStack
{"applicationID":"5","applicationName":"mestrado_simulacao","deviceName":"DHT11","devEUI":"221597e4529df57d","rxInfo":[{"gatewayID":"000000ffff001000","name":"ExpGW","rssi":-57,"loRaSNR":7,"location":{"latitude":0,"longitude":0,"altitude":0}}],"txInfo":{"frequency":915000000,"dr":5},"adr":false,"fCnt":0,"fPort":1,"data":"dHN8MTYyMjA2NDUzMjYxMA=="}

Para parar o Lora (quando o campo data não aparece) na máquina 177.104.61.126 você deve entrar na pasta /home/ubuntu/lorac e digitar o comando docker-compose stop depois para subir os serviços digitar docker-compose up -d

**Comandos para publicar no mosquitto para que o IoT Agent LoRa receba os dados encaminhados do IoT Agent Redirector:**
application/5/device/221597e4529df57d/rx

mosquitto_pub -h 177.104.61.27 -t application/5/device/221597e4529df57d/rx -m {"applicationID":"5","applicationName":"application","deviceName":"device","devEUI":"221597e4529df57d","txInfo":{"frequency":868300000,"dr":1},"adr":false,"fCnt":0,"fPort":1,"data":"dHN8MTYyMjAzOTQzMjUzMQ==", "create_date":"1622135321612"}
mosquitto_pub -h 177.104.61.27 -t application/5/device/221597e4529df57d/rx -m "{"applicationID":"5","applicationName":"application","deviceName":"device","devEUI":"221597e4529df57d","txInfo":{"frequency":868300000,"dr":1},"adr":false,"fCnt":0,"fPort":1,"data":"dHN8MTYyMjAzOTQzMjUzMQ=="}"
mosquitto_pub -h 177.104.61.126 -t application/5/device/221597e4529df57d/rx -m "{"applicationID":"5","applicationName":"application","deviceName":"device","devEUI":"221597e4529df57d","txInfo":{"frequency":868300000,"dr":1},"adr":false,"fCnt":0,"fPort":1,"data":"dHN8MTYyMjAzOTQzMjUzMQ=="}"
mosquitto_pub -h 35.247.200.4 -t application/5/device/221597e4529df57d/rx -m "{"applicationID":"5","applicationName":"application","deviceName":"device","devEUI":"221597e4529df57d","txInfo":{"frequency":868300000,"dr":1},"adr":false,"fCnt":0,"fPort":1,"data":"J3R8MTV8bXw2Ni4zMDAwMDN8dHN8MTYxNTk5Mjc2ODc3Myc="}"
mosquitto_pub -h 177.104.61.27 -t "application/5/device/221597e4529df57d/rx" -m "{\"applicationID\":\"5\",\"applicationName\":\"mestrado_simulacao\",\"deviceName\":\"DHT11\",\"devEUI\":\"221597e4529df57d\",\"rxInfo\":[{\"gatewayID\":\"000000ffff001000\",\"name\":\"ExpGW\",\"rssi\":-57,\"loRaSNR\":7,\"location\":{\"latitude\":0,\"longitude\":0,\"altitude\":0}}],\"txInfo\":{\"frequency\":915000000,\"dr\":5},\"adr\":false,\"fCnt\":0,\"fPort\":1,\"data\":\"dHN8MTYyMjA2NDUzMjYxMA==\"}"
mosquitto_pub -h 177.104.61.27 -t "application/5/device/221597e4529df57d/rx" -m "{\"applicationID\":\"5\",\"applicationName\":\"application\",\"deviceName\":\"device\",\"devEUI\":\"221597e4529df57d\",\"txInfo\":{\"frequency\":868300000,\"dr\":1},\"adr\":false,\"fCnt\":0,\"fPort\":1,\"data\":\"dHN8MTYyMjAzOTQzMjUzMQ==\",\"create_date\":\"1622135321612\"}"
mosquitto_pub -h 177.104.61.27 -t "application/5/device/221597e4529df57d/rx" -m "{\"applicationID\":\"5\",\"applicationName\":\"application\",\"deviceName\":\"device\",\"devEUI\":\"221597e4529df57d\",\"txInfo\":{\"frequency\":868300000,\"dr\":1},\"adr\":false,\"fCnt\":0,\"fPort\":1,\"data\":\"dHN8MTYyMjAzOTQzMjUzMQ==\"}"
mosquitto_pub -h 177.104.61.27 -t "application/5/device/221597e4529df57d/rx" -m "{\"applicationID\":\"5\",\"applicationName\":\"application\",\"deviceName\":\"device\",\"devEUI\":\"221597e4529df57d\",\"txInfo\":{\"frequency\":868300000,\"dr\":1},\"adr\":false,\"fCnt\":0,\"fPort\":1,\"data\":\"dHN8MTYyMjAzOTA1MDk4MQ==\"}"
ts|1622039050981 = dHN8MTYyMjAzOTA1MDk4MQ==
mosquitto_pub -h 177.104.61.27 -t "application/5/device/221597e4529df57d/rx" -m "{\"applicationID\":\"5\",\"applicationName\":\"application\",\"deviceName\":\"device\",\"devEUI\":\"221597e4529df57d\",\"txInfo\":{\"frequency\":868300000,\"dr\":1},\"adr\":false,\"fCnt\":0,\"fPort\":1,\"data\":\"dHN8MTYyMjAzOTA1MDY4MQ==\"}"
ts|1622039050681 = dHN8MTYyMjAzOTA1MDY4MQ==
 mosquitto_pub -h "localhost" -t "application/1/device/0123456789012345/rx" -m "{\"applicationID\":\"1\",\"applicationName\":\"app-lana\",\"deviceName\":\"dragino\",\"devEUI\":\"0123456789012345\",\"txInfo\":{\"frequency\":914900000,\"dr\":5},\"adr\":true,\"fCnt\":559,\"fPort\":1,\"data\":\"dHwxM3x5fDEz\"}"
mosquitto_pub -h 177.104.61.27 -t "application/5/device/221597e4529df57d/rx" -m "{\"applicationID\":\"5\",\"applicationName\":\"application\",\"deviceName\":\"device\",\"devEUI\":\"221597e4529df57d\",\"txInfo\":{\"frequency\":868300000,\"dr\":1},\"adr\":false,\"fCnt\":0,\"fPort\":1,\"data\":\"dHN8MTYyMjAzOTE2MTIxNQ==\"}"
ts|1622039161215 = dHN8MTYyMjAzOTE2MTIxNQ==
