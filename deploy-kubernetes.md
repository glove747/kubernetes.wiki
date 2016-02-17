# setup kube
wget https://github.com/kubernetes/kubernetes/releases/download/v1.2.0-alpha.7/kubernetes.tar.gz  
tar xf kubernetes.tar.gz  
cd kubernetes/server  
tar xf kubernetes-server-linux-amd64.tar.gz  
cd kubernetes/server/bin/  
APIserver本身需要的是kube-apiserver kube-scheduler kube-controller-manager kubecfg四个  
cp -a kube* /opt/bin/  
cp /root/kubernetes/cluster/ubuntu/master/init_conf/* /etc/init/  
cp /root/kubernetes/cluster/ubuntu/master/init_scripts/* /etc/init.d/  

# setup etcd
curl -L  https://github.com/coreos/etcd/releases/download/v2.2.5/etcd-v2.2.5-linux-amd64.tar.gz -o etcd-v2.2.5-linux-amd64.tar.gz  
tar xzvf etcd-v2.2.5-linux-amd64.tar.gz  
cp /root/etcd-v2.2.5-linux-amd64/etcd* /opt/bin/  
vi /etc/default/etcd  
ETCD_OPTS="-advertise-client-urls=http://0.0.0.0:4001"  
service etcd start