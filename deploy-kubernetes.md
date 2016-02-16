# 1. install docker on Host
   apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D  
   edit /etc/apt/sources.list.d/docker.list:  
        deb https://apt.dockerproject.org/repo ubuntu-trusty main  
   apt-get update  
   apt-cache policy docker-engine  
   apt-get install docker-engine       
   service docker start  

   
# 2. install and run docker-registry

   docker run -d -p 5000:5000 --net=host --restart=always --name registry registry  
   Note: images are stored in /var/lib/registry/docker/registry/v2/repositories  
   
   
# 3. install and run etcd

   docker pull ipolyzos/etcd  
   docker run --net=host -d ipolyzos/etcd:latest /go/bin/etcd --addr=127.0.0.1:4001 --bind-addr=0.0.0.0:4001 --data-dir=/var/etcd/data  


# 4. install and run the kubernetes master
   docker run --name kube_master --net host -i -t ubuntu /bin/bash   
   wget https://storage.googleapis.com/kubernetes-release/release/v1.0.3/bin/linux/amd64/kube-apiserver  
   wget https://storage.googleapis.com/kubernetes-release/release/v1.0.3/bin/linux/amd64/kube-controller-manager  
   wget https://storage.googleapis.com/kubernetes-release/release/v1.0.3/bin/linux/amd64/kube-scheduler  
   chmod +x *  
   ./kube-apiserver --etcd-servers=http://127.0.0.1:4001 --service-cluster-ip-range=10.9.0.0/16 --insecure-bind-address=0.0.0.0  &  
   ./kube-controller-manager --address=0.0.0.0 --master=127.0.0.1:8080  
   ./kube-scheduler --address=0.0.0.0 --master=127.0.0.1:8080  
