## Frontend

**Tehnoloogiad:**
* React.js / Vue.js (kasutajaliidese loomiseks)
* Leaflet.js / Google Maps API (kaardi ja liiklusvoogude kuvamiseks)

**Funktsioonid:**
* Kaart reaalajas liiklusandmetega
* Võimalus fooride käsitsi juhtimiseks
* Statistika ja analüütika



## Backend

**Tehnoloogiad:**
* Flask (Python) / Node.js (Express)
* FastAPI (kui on vaja kiiremat API-d)

**Peamised API-d:**

![image](https://github.com/user-attachments/assets/d41a1b44-205b-4b73-8216-0277d1c95ff1)



## Andmebaas

**Andmebaas:** PostgreSQL

**Struktuur:**

Tabel traffic_lights (Liiklusfoorid)

![image](https://github.com/user-attachments/assets/31e1db8b-4e16-44c8-8cfd-7ba53341eb2e)

Tabel logs (Sündmuste logi)

![image](https://github.com/user-attachments/assets/3f2daacd-3e92-463f-befd-79e3b6677958)


## Riistvaraline integratsioon

**Seadmed:**
* Liiklusandurid – koguvad andmeid autode arvust
* Kaamerad (OpenCV) – tuvastavad liiklusmustreid
* MQTT broker – suhtlus fooride ja serveri vahel

**Töövoog:**
1. Andurid ja kaamerad saadavad andmed serverisse.
2. Masinõppemudel analüüsib liiklusvooge.
3. Server otsustab, kas fooride ajastust tuleb muuta.
4. Foorid uuendavad signaale MQTT kaudu.