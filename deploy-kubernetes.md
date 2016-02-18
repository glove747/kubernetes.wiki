# prepare
wget https://github.com/kubernetes/kubernetes/releases/download/v1.2.0-alpha.7/kubernetes.tar.gz  
tar xf kubernetes.tar.gz  
cd kubernetes/server  
tar xf kubernetes-server-linux-amd64.tar.gz  
cd kubernetes/server/bin/  
APIserver:kube-apiserver kube-scheduler kube-controller-manager kubecfg 
cp -a kube* /opt/bin/  
cp /root/kubernetes/cluster/ubuntu/master/init_conf/* /etc/init/  
cp /root/kubernetes/cluster/ubuntu/master/init_scripts/* /etc/init.d/ (include etcd)  

# setup and run etcd
curl -L  https://github.com/coreos/etcd/releases/download/v2.2.5/etcd-v2.2.5-linux-amd64.tar.gz -o etcd-v2.2.5-linux-amd64.tar.gz  
tar xzvf etcd-v2.2.5-linux-amd64.tar.gz  
cp /root/etcd-v2.2.5-linux-amd64/etcd* /opt/bin/  
vi /etc/default/etcd  
ETCD_OPTS="-advertise-client-urls=http://0.0.0.0:4001"  
service etcd start

# start kube-master
BUG : ensure "if false && [ -x /sbin/initctl ] && /sbin/initctl version 2>/dev/null | grep -q upstart; then" in /etc/init.d/kube*  
vi /etc/default/kube-apiserver  
KUBE_APISERVER_OPTS="--address=0.0.0.0 \
--port=8080 \
--etcd_servers=http://127.0.0.1:4001 \
--logtostderr=true \
--portal_net=11.1.1.0/24"  
service kube-apiserver start

vi /etc/default/kube-controller-manager  
KUBE_CONTROLLER_MANAGER_OPTS="--master=127.0.0.1:8080 \
--address=0.0.0.0 \
--logtostderr=true"  
service kube-controller-manager start

vi /etc/default/kube-scheduler  
KUBE_SCHEDULER_OPTS="--logtostderr=true \
--address=0.0.0.0 \
--master=127.0.0.1:8080"  
service kube-scheduler start

cp /opt/bin/kubectl /usr/bin/  

# setup kube-minion
scp /root/kubernetes/cluster/ubuntu/minion/init_conf/* root@minion/etc/init/  
scp /root/kubernetes/cluster/ubuntu/minion/init_scripts/* root@minion/etc/init.d/  

install docker-engine  
apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D  
vi /etc/apt/sources.list.d/docker.list  
deb https://apt.dockerproject.org/repo ubuntu-trusty main  
apt-get update  
apt-get install docker-engine  
service kubelet start  
service kube-proxy start  

# testing
cd /opt/bin/  
./kubectl get nodes
  
create a pod  
refer to http://kamalmarhubi.com/blog/2015/09/06/kubernetes-from-the-ground-up-the-api-server/  
kubectl create -f nginx.json  