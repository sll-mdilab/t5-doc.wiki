### Allmänt
- [ ] Lasttest av T5 POC
- [ ] Lösningsförslag för ett SLL-övergripande T5 system (XDS vs mesh vs single server etc.)
- [ ] Överslag på datavolym på SLL-nivå
- [ ] Avstämning med GRATTIS och URIPA
- [ ] Testplan

### MTU - simulerad
- [x] Exempelfil från IHE
- [ ] Exempelfil från leverantörer (PCD-01 transaktioner)
- [x] Skapa exempelprogram som implementerar DOR

### MTU - helt ny
- [ ] Integration mot provuppställd patientmonitorsystem
- [ ] Integration mot VPN-integrerat patientmonitorsystem

### MTU - legacy med adapter
- [ ] Förslag samt POC kring hur patientidentifiering via ebox bör gå till (ex en webapp + korskopplingstabell?)
- [ ] Legacy-MTU: Säkra en ventilator med RS232-utgång
- [ ] Legacy-MTU: Säkra/köp en ebox. Behöver egentligen inte vara galvaniskt isolerad
- [ ] Legacy-MTU: Skriv/köp drivrutin 
- [ ] Legacy-MTU: Kontakta Capsuletech

### TFM-dataprocessor
- [ ] Integrationsdokumentation. En wiki-sida/excelfil metoder hur data lämnas/hämtas - se målbildsdokument
- [x] Camel, taknisk validering och jämförelse med andra protokoll
- [x] Konfiguration av Apache Camel utifrån behov
- [ ] Implementation av HL7v2-XML-konvertering
- [ ] Valideringsschema för HL7-indata till T5
- [ ] Införa enhetstestning för T5
- [ ] Utred om vi behöver stödja enhanced mode ACK vilket inte verkar stödjas fullt ut av HAPI
- [x] Utred mirth connect som alternativ integrationsplatform

### TFM-databas
- [ ] Val av db-produkt
- [ ] Skapa konfirguerering/intrimning av databas
- [ ] Bonus: Jämföra databasprestanda mellan db-implementationer

### Webapp
- [ ] Skapa specifikation / wireframe 
- [ ] Stäm av med Allan/läkare ("att det är coolt")
- [ ] Skapa MVP
- [ ] SKapa färdig app

### PDMS Integrationer
- [ ] GD CS MDIP platform på plats
- [ ] Integration mot demo-webapp på plats
- [ ] Bonus: Integration mot EK
- [ ] Monitor-integration mot HIS via PDQ

### Molnbaserad miljö
- [x] Sanity-check: AWS vs Azure vs DigitalOcean vs Rackspace
- [x] Skapa någon slags "plan" för miljön 
- [x] Registrera AWS-konto och fixa fakturering
- [ ] Skapa miljön deklarativt via Cloudformation / Puppet manifest etc. 
- [ ] Få upp monitorering

### Fysisk miljö
- [ ] Se till att peter/gustav/malin stämmer av ang. SLL's VMWare-miljö
- [ ] Ta kontroll över flera VMWare-miljön
- [ ] Migrera funktionalitet från AWS-miljön