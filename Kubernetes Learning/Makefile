.PHONY: run_website install_kind create_kind_cluster \
	create_docker_registry connect_registry_to_kind_network \
	connect_registry_to_kind create_kind_cluster_with_registry \
	delete_kind_cluster

run_website:
	docker build -t explorecalifornia.com . && \
	docker run --rm -d --name explorecalifornia.com -p 5000:80 explorecalifornia.com

stop_website:
	docker stop explorecalifornia.com

install_kind:
	curl --location --output ./kind https://github.com/kubernetes-sigs/kind/releases/download/v0.27.0/kind-linux-amd64 && \
	./kind --version

create_kind_cluster: install_kind create_docker_registry
	./kind create cluster --name explorecalifornia.com --config ./kind_config.yaml || true && \
	kubectl get nodes

create_docker_registry:
	if docker ps | grep -q 'registry'; \
	then echo "---> local repository already created; skipping"; \
	else docker run -d -p 5000:5000 --restart always --name registry registry:2; \
	fi

remove_docker_registry:
	docker update --restart=no registry && \
	docker stop registry && \
	docker rm registry

connect_registry_to_kind_network:
	docker network connect kind registry || true


connect_registry_to_kind: connect_registry_to_kind_network
	kubectl apply -f ./kind_configmap.yaml

create_kind_cluster_with_registry:
	$(MAKE) create_kind_cluster && $(MAKE) connect_registry_to_kind

delete_kind_cluster: remove_docker_registry
	./kind delete cluster --name explorecalifornia.com


generate_kubernetes_deployment_yaml:
	kubectl create deployment --dry-run=client --image=localhost:5000/explorecalifornia.com explorecalifornia.com --output=yaml > deployment.yaml


tag_and_push_image_to_local_registry: run_website create_kind_cluster_with_registry
	docker tag explorecalifornia.com localhost:5000/explorecalifornia.com && \
	docker push localhost:5000/explorecalifornia.com


apply_deployment_and_verify_deployment_created_port_mapping_to_deployment: generate_kubernetes_deployment_yaml
	kubectl apply -f deployment.yaml && \
	kubectl get pods -l app=explorecalifornia.com || true && \
	kubectl port-forward deployment/explorecalifornia.com 8080:80

#Instead of doing portforward every time you can create the service 
generate_kubernetes_service_yaml:
	kubectl create service clusterip --dry-run=client --tcp=80:80 explorecalifornia-svc --output=yaml > service.yaml

#Need to change the metadata.name after this command because metadata.name is not allowed to have dot

apply_service: 
	kubectl apply -f service.yaml

port_forward_service:
	kubectl port-forward service/explorecalifornia-svc 8080:80

generate_ingress_yaml:
	kubectl create ingress explorecalifornia.com --rule="explorecalifornia.com/=explorecalifornia-svc:80" --dry-run=client --output=yaml > ingress.yaml