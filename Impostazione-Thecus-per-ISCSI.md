# Impostazione volumi ISCSI su Thecus N8800PRO per TestBed OCP  
  
iSCSI (sta per "Internet SCSI") è un protocollo di comunicazione che permette di inviare comandi a dispositivi di memoria SCSI fisicamente collegati a server e/o altri dispositivi remoti (come ad esempio NAS o SAN). È un protocollo molto utilizzato in ambienti SAN poiché permette di consolidare l'archiviazione dei dati su dispositivi virtuali, collegati attraverso la rete, dando l'illusione di disporre localmente di un disco fisico che invece si trova in realtà su un dispositivo di storage remoto.  
     
Il concetto della tecnologia iSCSI e imitare in maniera virtuale quella fisica SCSI, che tramite un bus opportuno poteva mettere in contatto un device con delle periferiche.  
USB utilizza in maniera semplificata delle metodologie SCSI.  
      
A differenza del protocollo Fibre Channel consente l'impacchettamento su TCP/IP rendendo così possibile l'utilizzo dell'infrastruttura di rete esistente che rende di fatto possibile l'utilizzo su distanze maggiori.  
    
Il client utilizza quindi un driver, detto initiator, che consente di inviare all'host dove sono fisicamente ospitati i dischi, detto target, i comandi che consentono di leggere e scrivere il disco virtuale. L'initiator tipicamente si identifica tramite un codice alfanumerico, detto IQN (acronimo inglese di "iSCSI Qualified Name", in italiano "Nome Qualificato iSCSI") al quale può essere associata una policy di accesso basata sull'indirizzo IP mittente.  
  
## Creazione volumi su Thecus  
  
Per la creazione dei volumi ISCSI sul Thecus:    
1. connettersi all'interfaccia web, tramite una macchina della rete privata, all'indirizzo `192.168.1.100`  
2. Selezionare il menu "Archiviazione"->"Allocazione Spazio"    
3. Aggiungere un volume `target iSCSI` selezionando nome, dimensione e abilitando `Volume target iSCSI` (la scelta se utilizzare la password e opzionale)   
Il volume creato viene mostrato nella lista.  
  
## Installazione volumi target sulle macchine
  
http://www.server-world.info/en/note?os=CentOS_6&p=iscsi&f=2  
https://www.synology.com/en-us/knowledgebase/tutorials/518