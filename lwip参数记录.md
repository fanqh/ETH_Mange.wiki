# 1. 如何启动keepalive


## 1，打开keepalive的标志使能。
## 2，修改keepalive各个计数值，主要是改小，方便测试。
## 3，在pcb中需要置位keepalive的一个选项。pcb->so_options |= SOF_KEEPALIVE;

# 2.设置tcp/ip的保活设置。  
##      client_pcb->so_options |= SOF_KEEPALIVE;  
##      client_pcb->keep_idle = 50000;     // ms   tcp连接上5秒之后，发送第一keep_alive数据包。  
##      client_pcb->keep_intvl = 20000;   // ms   以后每隔2秒发送一个keep_alive数据包。  
##      client_pcb->keep_cnt = 5;      // 如果联系5次没有收到对方回应的keep_alive数据包。则认为已经断开连接

# 3，TCP_FAST_INTERVAL   TCP_SLOW_INTERVAL
## tcp_fasttmr()每TCP_FAST_INTERVAL毫秒调用一次，tcp_slowtmr()每 TCP_SLOW_INTERVAL毫秒调用一次  