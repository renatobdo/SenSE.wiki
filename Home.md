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



version: "3.1"
services:
  iot-agent:
    build: .
    hostname: iot-agent
    container_name: iot-agent
    expose:
      - "3456"
    ports:
      - "3456:3456"
    networks:
      - default
    environment: 
      - TZ=America/Sao_Paulo
    volumes:
      - "/etc/timezone:/etc/timezone:ro"
      - "/etc/localtime:/etc/localtime:ro"

  # IoT-Agent is configured for the UltraLight Protocol
  iot-agentxml:
    image: fiware/iotagent-xml
    build:
      context: iot-agent
      dockerfile: Dockerfile
    hostname: iot-agentxml
    container_name: fiware-iot-agentxml
    depends_on:
      - mongo-db
    networks:
      - default
    expose:
      - "${IOTA_NORTH_PORT}"
      - "${IOTA_SOUTH_PORT}"
    ports:
      - "${IOTA_NORTH_PORT}:${IOTA_NORTH_PORT}" # localhost:4041
      - "${IOTA_SOUTH_PORT}:${IOTA_SOUTH_PORT}" # localhost:7896
    environment:
      - IOTA_CB_HOST=orion # name of the context broker to update context
      - IOTA_CB_PORT=${ORION_PORT} # port the context broker listens on to update context
      - IOTA_NORTH_PORT=${IOTA_NORTH_PORT}
      - IOTA_REGISTRY_TYPE=mongodb #Whether to hold IoT device info in memory or in a database
      - IOTA_LOG_LEVEL=DEBUG # The log level of the IoT Agent
      - IOTA_TIMESTAMP=true # Supply timestamp information with each measurement
      - IOTA_CB_NGSI_VERSION=v2 # use NGSIv2 when sending updates for active attributes
      - IOTA_AUTOCAST=true # Ensure Ultralight number values are read as numbers not strings
      - IOTA_MONGO_HOST=mongo-db # The host name of MongoDB
      - IOTA_MONGO_PORT=${MONGO_DB_PORT} # The port mongoDB is listening on
      - IOTA_MONGO_DB=iotagentxml # The name of the database used in mongoDB
      - IOTA_HTTP_PORT=${IOTA_SOUTH_PORT} # The port used for device traffic over HTTP
      - IOTA_PROVIDER_URL=http://iot-agent:${IOTA_NORTH_PORT}
      - IOTA_DEFAULT_RESOURCE=/iot/xml
    healthcheck:
      test: curl --fail -s http://iot-agent:${IOTA_NORTH_PORT}/iot/about || exit 1

 # IoT-Agent is configured for the JSON Protocol
  iot-agentjson:
    image: fiware/iotagent-json:${JSON_VERSION}
    hostname: iot-agentjson
    container_name: fiware-iot-agentjson
    depends_on:
      - mongo-db
    networks:
      - default
    expose:
      - "${IOTA_NORTH_PORT2}"
      - "${IOTA_SOUTH_PORT2}"
    ports:
      - "${IOTA_NORTH_PORT2}:${IOTA_NORTH_PORT2}" # localhost:4041
      - "${IOTA_SOUTH_PORT2}:${IOTA_SOUTH_PORT2}" # localhost:7896
    environment:
      - IOTA_CB_HOST=orion # name of the context broker to update context
      - IOTA_CB_PORT=${ORION_PORT} # port the context broker listens on to update context
      - IOTA_NORTH_PORT=${IOTA_NORTH_PORT2}
      - IOTA_REGISTRY_TYPE=mongodb #Whether to hold IoT device info in memory or in a database
      - IOTA_LOG_LEVEL=DEBUG # The log level of the IoT Agent
      - IOTA_TIMESTAMP=true # Supply timestamp information with each measurement
      - IOTA_CB_NGSI_VERSION=v2 # use NGSIv2 when sending updates for active attributes
      - IOTA_AUTOCAST=true # Ensure Ultralight number values are read as numbers not strings
      - IOTA_MONGO_HOST=mongo-db # The host name of MongoDB
      - IOTA_MONGO_PORT=${MONGO_DB_PORT} # The port mongoDB is listening on
      - IOTA_MONGO_DB=iotagentjson # The name of the database used in mongoDB
      - IOTA_HTTP_PORT=${IOTA_SOUTH_PORT2} # The port used for device traffic over HTTP
      - IOTA_PROVIDER_URL=http://iot-agent:${IOTA_NORTH_PORT2}
      - IOTA_DEFAULT_RESOURCE=/iot/json
    healthcheck:
      interval: 5s
  
  # IoT-Agent is configured for the UltraLight Protocol
  iot-agentul:
    image: fiware/iotagent-ul:${ULTRALIGHT_VERSION}
    hostname: iot-agent
    container_name: fiware-iot-agentul
    depends_on:
      - mongo-db
    networks:
      - default
    expose:
      - "${IOTA_NORTH_PORT3}"
      - "${IOTA_SOUTH_PORT3}"
    ports:
      - "${IOTA_NORTH_PORT3}:${IOTA_NORTH_PORT3}" # localhost:4041
      - "${IOTA_SOUTH_PORT3}:${IOTA_SOUTH_PORT3}" # localhost:7896
    environment:
      - IOTA_CB_HOST=orion # name of the context broker to update context
      - IOTA_CB_PORT=${ORION_PORT} # port the context broker listens on to update context
      - IOTA_NORTH_PORT=${IOTA_NORTH_PORT3}
      - IOTA_REGISTRY_TYPE=mongodb #Whether to hold IoT device info in memory or in a database
      - IOTA_LOG_LEVEL=DEBUG # The log level of the IoT Agent
      - IOTA_TIMESTAMP=true # Supply timestamp information with each measurement
      - IOTA_CB_NGSI_VERSION=v2 # use NGSIv2 when sending updates for active attributes
      - IOTA_AUTOCAST=true # Ensure Ultralight number values are read as numbers not strings
      - IOTA_MONGO_HOST=mongo-db # The host name of MongoDB
      - IOTA_MONGO_PORT=${MONGO_DB_PORT} # The port mongoDB is listening on
      - IOTA_MONGO_DB=iotagentul # The name of the database used in mongoDB
      - IOTA_HTTP_PORT=${IOTA_SOUTH_PORT3} # The port used for device traffic over HTTP
      - IOTA_PROVIDER_URL=http://iot-agent:${IOTA_NORTH_PORT3}
      - IOTA_DEFAULT_RESOURCE=/iot/d
    healthcheck:
      interval: 5s

  mosquitto:
    image: eclipse-mosquitto
    hostname: mosquitto
    container_name: mosquitto
    expose:
      - "1883"
      - "9001"
    ports:
      - "1883:1883"
      - "9001:9001"
    networks:
      - default
    environment: 
      - TZ=America/Sao_Paulo
    volumes:
      - "/etc/timezone:/etc/timezone:ro"
      - "/etc/localtime:/etc/localtime:ro"

  mongo-db:
    image: mongo:3.6
    hostname: mongo-db
    container_name: db-mongo
    expose:
      - "27017"
    ports:
      - "27017:27017"
    networks:
      - default
    command: --bind_ip_all --smallfiles
    environment: 
      - TZ=America/Sao_Paulo
    volumes:
      - mongo-db:/data
      - "/etc/timezone:/etc/timezone:ro"
      - "/etc/localtime:/etc/localtime:ro"

  orion:
    image: fiware/orion:2.0.0
    hostname: orion
    container_name: fiware-orion
    depends_on:
      - mongo-db
    networks:
      - default
    expose:
      - "1026"
    ports:
      - "1026:1026"
    command: -dbhost mongo-db -logLevel DEBUG -corsOrigin __ALL
    environment: 
      - TZ=America/Sao_Paulo
    volumes:
      - "/etc/timezone:/etc/timezone:ro"
      - "/etc/localtime:/etc/localtime:ro"


  crate-db:
    image: crate/crate
    hostname: crate-db
    container_name: db-crate
    ports:
      # Admin UI
      - "4200:4200"
      # Transport protocol
      - "4300:4300"
    command: -Cnetwork.host=_eth0_ -Ccluster.name=democluster -Chttp.cors.enabled=true -Chttp.cors.allow-origin="*"
    environment: 
      - TZ=America/Sao_Paulo
    volumes:
      - "/etc/timezone:/etc/timezone:ro"
      - "/etc/localtime:/etc/localtime:ro"

  quantum-leap:
    image: smartsdk/quantumleap
    hostname: quantum-leap
    container_name: fiware-quantum-leap
    ports:
      - "8668:8668"
    depends_on:
      - crate-db
    volumes:
      - "/etc/timezone:/etc/timezone:ro"
      - "/etc/localtime:/etc/localtime:ro"
    environment:
      - CRATE_HOST=crate-db
      - TZ=America/Sao_Paulo

networks:
  default:
    ipam:
      config:
        - subnet: 192.168.3.0/24

volumes:
  mongo-db:
  cratedb:
     
