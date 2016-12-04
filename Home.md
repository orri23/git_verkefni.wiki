#Velkominn á Wiki síðuna fyrir hópverkefnið okkar!

##Höfundar: Kjartan Már Andersen og Kristófer Orri Guðmundsson

##Verkefnalýsing: 

Setja upp Windows Server og setja upp Router. Setja upp Windows 8.1 og Ubuntu sem hosts.     
Reyna að fá þetta þrennt til að tala saman, og setja upp Group Policy fyrir Windows 8.1 vélina,       
og tengja Ubuntu vélina við Active Directory.       


##Verkefnaskipting

Kjartan sá um stillingar á Linux, og Kristófer sá um Windows, en við báðir sáu um Serverinn.


##Skýring á afurð

Við notuðum VirtualBox til að setja upp vélarnar. Hver host fékk network sem var subnettað, sem sagt
að Linux væri með eitt net og Windows væri í öðru neti. Við notuðum DHCP til að dreyfa IP tölum, og settum upp DNS og NAT. 
Við notuðum RIP til að tengja Windows 8 og Ubuntu vélarnar við netið. 
Fyrir Windows 8.1 settum við Group Policy til að stjórna hvað hver notandi gat gert. Hver hópur hefur sinn eigin prentara
og svo er sameiginlegur prentari. Það eru fjögur share, hóparnir þrír eru með sitt eigið share en það er eitt share fyrir alla. Þessi share eru með mismunandi disk space (þeim var úthlutað mismunandi disk space með quota).
Fyrir Ubuntu settum við upp tengingu við Active Directory þannig að þú getur loggað inn sem notandi úr Active Directory.

Virknin á verkefninu er eftirfarandi á myndbandi: https://www.youtube.com/watch?v=W_H2MKUHnmE

##Næstu skref
Næstu skref væru til dæmis að gera VPN (Virtual Private Network). 


##Hvernig tókst til, með hvaða hætti var samvinnan
Við gerðum það þannig að við vorum með VirtualBox sem við notuðum til að 'logga' inn á Windows Server-inn, Ubuntu (Linux) 
og Windows 8 vélina. Síðan var Kristófer inn á Windows servernum og Windows 8 vélinni á meðan Kjartan var á Ubuntu. Svo 
hjálpum við hvort öðrum þegar við átti. Þannig við vorum meira og minna saman að vinna að þessu. Gott samstarf. 



