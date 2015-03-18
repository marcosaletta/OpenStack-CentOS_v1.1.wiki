# Impostazione volumi ISCSI su Thecus N8800PRO per TestBed OCP  
  
Il concetto della tecnologia iSCSI e imitare in maniera virtuale quella fisica SCSI, che tramite un bus opportuno poteva mettere in contatto un device con delle periferiche.  
USB utilizza in maniera semplificata delle metodologie SCSI.  

  
## Creazione volumi su Thecus  
  
Per la creazione dei volumi ISCSI sul Thecus:    
1. connettersi all'interfaccia web, tramite una macchina della rete privata, all'indirizzo `192.168.1.100`  
2. Selezionare il menu "Archiviazione"->"Allocazione Spazio"    
3. Aggiungere un volume `target iSCSI` selezionando nome, dimensione e abilitando `Volume target iSCSI` (la scelta se utilizzare la password e opzionale)   
Il volume creato viene mostrato nella lista.  
  
## Installazione volumi target sulle macchine
