# 👂 Earthquake Data Stream Consumer (`earthquake-consumer`)

This microservice acts as the **Consumer** for the real-time earthquake event stream published by the `earthquake-service`. It is designed to demonstrate asynchronous event consumption using **Kafka** and the **`node-rdkafka`** library.

## ✨ Key Features

  * **Kafka Consumer:** Subscribes to the `transaction-service-topic` to receive all published earthquake events.
  * **Real-Time Processing:** Consumes and logs messages as they arrive, demonstrating low-latency stream processing.
  * **Consumer Group:** Utilizes a **`groupId`** for coordinated and scalable message consumption.
  * **Base Technology:** Built on **Express.js** and Node.js.
  * **Configuration:** Manages Kafka connection details and consumer group settings using **`dotenv`**.

-----

## 🛠️ System Requirements

To run this project, you need the following installed:

1.  **Node.js** (v18 or higher)
2.  **npm** (Node Package Manager)
3.  **Docker & Docker Compose** (to run the Kafka Cluster)
4.  **`earthquake-service`** must be running to produce the stream.

-----

## ⚙️ Configuration and Local Execution

### Step 1: Clone the Repository & Install Dependencies

```bash
# Clone the repository
git clone [Your Repository URL] earthquake-consumer
cd earthquake-consumer

# Install Node.js packages (includes node-rdkafka)
npm install
```

### Step 2: Configure Environment Variables

Create a **`.env`** file in the project's `configs` directory with the following variables. Note the unique `KAFKA_GROUP_ID` for this consumer.

```env
# SERVER CONFIGURATION
PORT=3002

# KAFKA CONFIGURATION
KAFKA_CLIENT_ID=earthquake-consumer-service
# Use the external port mapped in docker-compose
KAFKA_BROKERS=localhost:29092
KAFKA_TOPIC=earthquake-service-topic
KAFKA_GROUP_ID=earthquake-consumer-group
```

### Step 3: Start the Infrastructure

Ensure your Kafka cluster (Kafka, Zookeeper, Kafka UI) is running, typically using the `docker-compose.yml` file from the producer service directory.

```bash
# Execute from your Kafka infrastructure directory
docker compose up -d
```

### Step 4: Start the Microservice

The consumer logic is executed upon application startup via `app.js`.

```bash
# Start the consumer microservice
npm start
```

### ✅ Verification

Once started, the consumer will wait for messages.

1.  **Start the Producer:** In a separate terminal, start the `earthquake-service` and send the **`POST /earthquake-events/start`** request.
2.  **Monitor the Consumer:** The console output for the `earthquake-consumer` will begin showing:
    ```
    Earthquake Consumer started { port: 3002 }
    Got message!
    { id: '...', magnitude: 3.5, location: { latitude: '...' } }
    Got message!
    { id: '...', magnitude: 5.1, location: { latitude: '...' } }
    ```
    This confirms the consumer is successfully reading and deserializing the real-time events.

-----

## 💻 Project Structure

```
.
├── configs/
│   └── .env            # Environment variables
├── src/
│   ├── config/         # Configuration validation logic
│   ├── services/       # Consumer logic (earthquake.js)
│   ├── modules/        # Consumer module setup (kafkamodule.js)
│   ├── index.js        # Main entry point (server)
│   └── app.js          # Express app and startup logic
└── package.json
```

-----

## 🧑‍💻 Contributions

Feel free to open issues or submit pull requests for bug fixes, new features, or improvements\!