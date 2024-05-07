
## Use Case Login


### Beschreibung:

Als ein Benutzer will ich mich auf ApeRepublic mit meiner Konto anmelden.
Der folgende Use Case beschreibt den Prozess des LogIn in der Trading Simulator Web-Anwendung

### Akteur:
 
**User:** Der Anwender, der die Trading Simulator Web-Anwendung verwendet.


### Voraussetzung:

1-Der Benutzer ist noch nicht angemeldet, aber er hat ein Account auf ApeRepublic

2-Der Benutzer meldet sich mit username und Password an 

3-Wenn Benutzer vergisst den Password, kann er ein neues erstellen


### UI Design:


![image](https://github.com/SE-TINF22B2/G3-ApeRepublic/assets/90132658/5a9dba5a-09aa-4715-b2c2-f85d41efed75)


oder (muss im Team noch über Mockup besprechen)


![image](https://github.com/SE-TINF22B2/G3-ApeRepublic/assets/90132658/ea38ec6a-0cfd-4f16-850f-003fee3fe6e0)


### Flow of events  https://miro.com/app/board/uXjVNRngQFM=/

![image](https://github.com/SE-TINF22B2/G3-ApeRepublic/assets/90132658/ae84a7bb-b865-4407-bcad-4aedd31c997d)



### Sequenzdiagram:

![image](https://github.com/SE-TINF22B2/G3-ApeRepublic/assets/90132658/31008ffb-2b61-4909-b571-4c55ad62c912)

### Alternative Ablauf:
Falls der User sein Passwort vergisst, kann er an Passwort vergessen linken um neues Passwort zu erstellen. 

### Nachbedingung:
- Die Datenbank erhält den Login Daten. Falls Anmeldeinformationen korrekt eingetragen wurde, kann der Benutzer zum Main Page erreichen





## Usecase Registrierung

***


### Beschreibung:

Dieser Use Case ermöglicht es einem Benutzer, ein neues Konto zu erstellen.

### Aktuer:

**User:** Der Anwender, der die Trading Simulator Web-Anwendung verwendet.

### Voraussetzung:

1. Der Benutzer hat keinen Account auf ApeRepublic.

2. Der Benutzer benötigt einen eindeutigen Name und Email, unter dem ApeRepublic erreichbar ist. Diese Name und Emali sollte noch nicht von jemand anderem registriert worden sein.

3. Der Benutzer benötigt ein gültiges Passwort, um die Sicherheit seines Kontos zu gewährleisten

### UI Design:

![image](https://github.com/SE-TINF22B2/G3-ApeRepublic/assets/90132658/db860742-3eac-494a-8068-31a8699dde05)


### Flow of events https://miro.com/app/board/uXjVNQdfK18=/

![image](https://github.com/SE-TINF22B2/G3-ApeRepublic/assets/90132658/a0d6d9d2-24c9-40e4-b99c-a3f2a6292404)


### Sequenzdiagram(Falls Vorhanden)**  
https://miro.com/app/board/uXjVNNh9vPE=/

![image](https://github.com/SE-TINF22B2/G3-ApeRepublic/assets/90132658/71bf1ad7-e897-4929-bb02-d357ff2867fe)


### Nachbedingung:
Nachdem ein Benutzer seine Registrierungsdaten eingegeben hat ( Benutzername, E-Mail, Passwort), werden diese Informationen in Datenbank gespeichert, um später auf sie zugreifen zu können, wenn der Benutzer sich anmeldet oder andere Aktionen ausführt.




## Use case Passwort vergessen 

***

### Beschreibung

In diesem Usecase kann ein Benutzer seine Email eingeben, um ein neues Passwort zu erstellen.

### Voraussetzung

1-Der Benutzer hat bereits ein Account 

2- Der Benutzer hat sein Passwort vergessen

3- Der Benutzer soll sein Email eingeben, um ein neues Passwort erstellen zu können.


### 2-UI Design

![image](https://github.com/SE-TINF22B2/G3-ApeRepublic/assets/90132658/d32b6e4e-9402-4206-aa66-22932342ea1d)




## Use Case: Aktienkauf im Trading Simulator

### Beschreibung:
Ein Anwender möchte im Trading Simulator Aktien kaufen, um seine Handelsstrategien zu testen und Erfahrungen im virtuellen Handel zu sammeln. 

Der folgende Use Case beschreibt den Prozess des Aktienkaufs in der Trading Simulator Web-Anwendung.


### Akteur:
- **User:** Der Anwender, der die Trading Simulator Web-Anwendung verwendet.

### Vorbedingungen:
- Der User hat sich erfolgreich in der Trading Simulator Web-Anwendung angemeldet.
- Der User hat ein virtuelles Konto mit ausreichendem Guthaben erstellt.
- Der User hat (...)

### Hauptablauf:

![Aktienkauf Flowchart](https://private-user-images.githubusercontent.com/147487525/285650393-bfab1612-7e22-48fe-ba6e-cdbc1fdcc2d4.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTEiLCJleHAiOjE3MDEwMDE4NzcsIm5iZiI6MTcwMTAwMTU3NywicGF0aCI6Ii8xNDc0ODc1MjUvMjg1NjUwMzkzLWJmYWIxNjEyLTdlMjItNDhmZS1iYTZlLWNkYmMxZmRjYzJkNC5qcGc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBSVdOSllBWDRDU1ZFSDUzQSUyRjIwMjMxMTI2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDIzMTEyNlQxMjI2MTdaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xNGMxN2ZkOTZkMTU3MmFkODk4YzNkNDlkNWFmYzVkZWEyZmQ3YmVlYjVkNGM1YjI1MDI0MjU3YWU5NDE1ZDhkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.Hr_Ux4AAg6w5_08Vxml8zl6WAIvsoJtKqz_7EHHxxgs)

1. Der User navigiert zur Handelsseite im Angular-Frontend der Web-Anwendung.

3. Der User wählt eine bestimmte Aktie aus der Liste der verfügbaren Aktien aus, die er kaufen möchte indem er die ISIN (Symbol) der Aktie in die Suchleiste eigibt.

4. Die Web-Anwendung zeigt dem User detaillierte Informationen zur ausgewählten Aktie an, einschließlich des aktuellen Kurses, Handelshistorie und möglicher Handelsgebühren.

5. Der User gibt die Anzahl der Aktien ein, die er kaufen möchte.

6. Die Angular-Komponenten erfassen die Usereingaben und senden eine Anfrage an den TradeController im Spring-Boot-Backend.

6. Der aktuelle Kurspreis wird abgefragt und der Gesamtpreis wird kalkuliert und angezeigt.

7. Der User bestätigt die Transaktion.

8. Der Server überprüft das virtuelle Konto des Users, um sicherzustellen, dass ausreichendes Guthaben vorhanden ist.

9. Falls ausreichendes Guthaben vorhanden ist, wird die Handelsaktivität in der Datenbank gespeichert, und der entsprechende Geldbetrag wird vom virtuellen Konto des Users abgezogen.

10. Der Server gibt eine Bestätigung an den Client zurück, der daraufhin eine Erfolgsmeldung an die Angular-Komponenten sendet.

11. Die Angular-Komponenten aktualisieren die Useroberfläche, um die neuen Positionen des Users und die aktualisierte Kontobalance anzuzeigen.

### Alternativer Ablauf:

- Falls das virtuelle Konto des Users nicht ausreichend Guthaben aufweist, wird die Transaktion abgelehnt. Der User erhält eine entsprechende Fehlermeldung, und die Handelsaktivität wird nicht durchgeführt.

### Nachbedingungen:
- Die Datenbank enthält einen Eintrag für die (nicht) durchgeführte Handelsaktivität des Users.
- Die Useroberfläche zeigt aktualisierte Informationen zu den Kontopositionen und der Kontobalance des Users.


## Use Case: Usersuche nach eindeutiger ID im Trading Simulator

### Beschreibung:
Ein Benutzer möchte im Trading Simulator einen anderen Benutzer über eine eindeutige ID suchen, um dessen Handelsaktivitäten oder Portfolio anzusehen. Der folgende Use Case beschreibt den Prozess der Usersuche nach einer eindeutigen ID in der Trading Simulator Web-Anwendung.

### Akteure:
- **Suchender Benutzer:** Der Anwender, der die Trading Simulator Web-Anwendung verwendet und nach einem anderen Benutzer sucht.
- **Gesuchter Benutzer:** Der Benutzer, den der Suchende finden möchte.

### Vorbedingungen:
- Der Suchende Benutzer hat sich erfolgreich in der Trading Simulator Web-Anwendung angemeldet.

### Hauptablauf:

![Usersuche Flowchart](https://private-user-images.githubusercontent.com/147487525/282704990-7aafb85c-cf70-4ec7-ad1d-cf7d3356368f.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTEiLCJleHAiOjE3MDEwMDA3ODcsIm5iZiI6MTcwMTAwMDQ4NywicGF0aCI6Ii8xNDc0ODc1MjUvMjgyNzA0OTkwLTdhYWZiODVjLWNmNzAtNGVjNy1hZDFkLWNmN2QzMzU2MzY4Zi5qcGc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBSVdOSllBWDRDU1ZFSDUzQSUyRjIwMjMxMTI2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDIzMTEyNlQxMjA4MDdaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT05YmI1NDA1ZGM0NzZiYTg5ZTQxNTY1NTMxZWMxOGU3MTdmYjQ1MWZjMTYwZjljYTRhNzBhM2M4YjcxNWIyZGQ5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.hQ90MduBV8XIP7UoEjJo0NGW_0OJrHwNys1_GSs2BPc)


