# Makefile for automating Kubernetes deployment

.PHONY: build docker push deploy clean

build:
	mvn clean install -DskipTests

docker:
	docker build -t hospital-backend .

push:
	docker push hospital-backend

deploy:
	kubectl apply -f k8s/deployment.yaml
	kubectl apply -f k8s/service.yaml
	kubectl apply -f k8s/hpa.yaml
	kubectl apply -f k8s/ingress.yaml
	kubectl apply -f k8s/secret.yaml

clean:
	mvn clean