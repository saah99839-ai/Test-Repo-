
IP Address has => Networks and Hosts and we can know numbers of network and numbers and host depending on SubnetMask 

Networks have different classes like A , B , C , D , E

@Network A=> 
starts from 1 , 126 and have 1 network and 3 hosts 
subnet mask : 255.0.0.0


@Network B => Starts from 128 to 191 and have 2 Networks and 2 hosts 
subnet Mask => 255.255.0.0 

@Network C=> Starts from 192 to 255 and have 3 Networks and 1 hosts 
subnet Mask => 255.255.255.0 

@Network D => 124 to  239  specialize in Multicast Devices and use OSPF protocols using ip 244.0.0.5


@Network E => Starts from 240 to 255 and specialize in researching on IPS

There is a LoopBack IP => 127.0.0.1 
And specialize in troubleshooting like check on NIC Card and internet on the device when we face trouble in Network 


Types of IP Address =>

Public and Private 
we can access the internet using Public IP address

and we get that public IP from ISP

Process of How we connect to the internet => 

DHCP Servers gives private IPS to our devices in homes or companies
and when we need to access the internet the Nat on the router translate private ip to public ip and after ending using of internet the same translation happens 

IPV4 Has 4 Billion IPS consist from 32 bits 

IPV6 Has 2^128 of IPS Consist from 9 groups of hex Decimals and 128 bits as well 



Difference Between    Same-Layer Interaction VS Adjacent-Layer Interaction


هو التفاعل **الرأسي (عمودياً)** داخل **نفس الجهاز** بين طبقة والطبقة التي تعلوها أو تليها مباشرة.

- **عند الإرسال (Encapsulation / تغليف البيانات):** الطبقة الأعلى تسلم البيانات مع تعليماتها للطبقة التي تحتها مباشرة عبر واجهة تُسمى **Service Interface**. مثلاً: Application تسلم بياناتها إلى Transport، وTransport تسلمها إلى Network، وهكذا نزولاً إلى Physical.
    
- **عند الاستقبال (Decapsulation / فك التغليف):** البيانات تصعد من الأسفل للأعلى، وكل طبقة تأخذ ما يخصها وتسلم الباقي للطبقة التي فوقها.
    

#### ثانياً: Same-Layer Interaction (التفاعل بين الطبقات المتناظرة)

هو التفاعل **الأفقي (منطقياً)** بين **نفس الطبقة** في جهاز الإرسال ونفس الطبقة في جهاز الاستقبال (مثلاً: Transport Layer في جهازك مع Transport Layer في السيرفر).

- **كيف يتم؟** عبر **بروتوكول الطبقة (Layer Protocol)**، مثل بروتوكول TCP أو HTTP.
    
- **السر هنا:** هذا التفاعل **منطقي (Virtual / Logical)** وليس اتصالاً مباشراً بالأسلاك؛ لأن البيانات في الحقيقة تنزل في جهازك إلى الطبقة الفيزيائية، وتنتقل عبر الكابل أو الهواء، ثم تصعد في الجهاز الآخر إلى نفس الطبقة. لكن الطبقتين تتفاهمان كأن بينهما قناة مباشرة بفضل الترويسات (**Headers**) الخاصة بكل طبقة.



Point to Point Communication => when u connect to device with direct connection 

Host to Host Communication => Happens on transport layer and on this layer the data begin to transfer to another device over the network 

Process to Process Communication => happens on Application Layer when we send data to another device to data is didn't depend on the data is reach to target device is depending on reach to target app on this device and Process means that device can run a lot of apps and services like google , game , Downloading and send emails 


