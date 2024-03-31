**Repository Description**

This repository contains a demand forecasting application built with Python, utilizing TensorFlow for creating a neural network model to forecast product demand based on historical sales data. The application integrates with Apache Kafka for data streaming, allowing for dynamic demand predictions. This setup is containerized using Docker to streamline the deployment and execution environment, ensuring consistency across different setups.

**Features**
* Demand forecasting with a neural network model
* Data preprocessing and visualization
* Data streaming with Kafka
* Containerized setup with Docker for easy deployment

**Prerequisites**
* Docker and Docker Compose
* Python 3.11.1
* Apache Kafka (included in the Docker setup)

**Application Setup**
* Clone this repository to your local machine.
* Install the required Python libraries: **pandas numpy tensorflow matplotlib scikit-learn keras kafka-python**

**Setting Up Docker and Kafka**

Ensure Docker and Docker Compose are installed on your system. If not, follow the Docker installation steps included in **Docker.txt**.
To launch Kafka and Zookeeper instances, navigate to the repository's root directory and run: **sudo docker-compose up -d**

1. Verify that Kafka and Zookeeper are running correctly: 

**sudo docker-compose ps**

2. Create topic in Kafka:
 
**sudo docker exec -it <kafka_container_name> kafka-topics --create --topic <kafka_topic_name> --partitions 1 --replication-factor 1 --if-not-exists --bootstrap-server localhost:9092**

3. Start the Kafka and Zookeeper services (if not already running):

**sudo docker-compose up -d**

4. To stop the Kafka and Zookeeper services without removing them:

**docker-compose stop**

To stop and remove all Docker containers associated with the application:

**docker-compose down**

**Running the Application**
Execute the demand_forecasting.py script to start the demand forecasting process (in console without visualization):
python demand_forecasting.py
Or run demand_forecasting.ipynb in Jupyter Notebook

