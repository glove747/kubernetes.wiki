# setup kube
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

# start kube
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