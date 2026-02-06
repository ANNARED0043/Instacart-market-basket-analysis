Environment

Google Cloud VM (≥ 8 vCPU, 16GB RAM, Docker + Docker Compose installed)

Directory: ~/finalproject/spark/

Dockerfile.spark311

docker-compose.yml

nbs/ (contains project.ipynb)

data/ (Instacart dataset or Kaggle link)

Run the Project

Build Spark image

cd ~/finalproject/spark
docker build -t spark-350-py311:latest -f Dockerfile.spark311 .


Start the cluster

docker compose up -d


Open UIs

Jupyter: http://<VM-IP>:8888/?token=Zy2004040403

Spark UI: http://<VM-IP>:8080

HDFS UI: http://<VM-IP>:9870

Run notebook

In Jupyter, open nbs/project.ipynb

Run all cells sequentially


Stop and clean
docker compose down
docker system prune -f

Dataset

Instacart Market Basket dataset:
https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis

(Place under nbs/data/ if running locally)