# Voraussetzung

https://de.libreoffice.org/get-help/system-requirements/<br>

# Windows 
Oracle Java ab 1.8<br>
https://www.java.com/de/download/manual.jsp<br>

LibreOffice Calc ab Version 6.0 oder höher<br>
https://de.libreoffice.org/download/libreoffice-fresh/<br>
<br>
**Could not create Java implementation loader**<br>
! 32/64 Bit Java Version muss zum Libre 32/64 Bit Version passen.<br>
[Fehlermeldung Could not create Java implementation loader](https://newyear2006.wordpress.com/2018/08/12/beim-versuch-eine-libreoffice-erweiterung-hinzuzufgen-kommt-die-fehlermeldung-could-not-create-java-implementation-loader/)
<br>

# Extension installieren
Jeweils die aktuellste Version von [hier](https://github.com/michaelmassee/Petanque-Turnier-Manager/releases) herunterladen. (PetanqueTurnierManager-vx.xx.oxt) <br>
Dann diese [Anleitung](https://help.libreoffice.org/Common/Extension_Manager/de#So_installieren_Sie_eine_Extension) folgen zum Installieren.



# Ubuntu

### LibreOffice fresh
https://wiki.ubuntuusers.de/LibreOffice/Installation/<br>
https://launchpad.net/~libreoffice/+archive/ubuntu/ppa<br>

sudo add-apt-repository ppa:libreoffice/ppa<br>
sudo apt-get update<br>
sudo apt-get install libreoffice<br>
sudo apt-get install libreoffice-l10n-de<br>
sudo apt-get install libreoffice-help-de<br>

## Java 8 installieren:

Auf Grund der geänderte Lizenz Bedingung von Oracle wird das PPA nicht mehr weiter gepflegt.<br>
_Oracle Java (JDK) 8 / 9 Installer PPA<br>_
_https://launchpad.net/~webupd8team/+archive/ubuntu/java<br>_

### AdoptJDK
https://launchpad.net/~rpardini/+archive/ubuntu/adoptopenjdk <br>

sudo add-apt-repository ppa:rpardini/adoptopenjdk<br>
sudo apt-get update<br>
sudo apt-get install adoptopenjdk-8-jre-hotspot-installer<br>
sudo apt-get install adoptopenjdk-8-jre-hotspot-set-default<br>

## java-common
wenn nicht vorhanden, siehe Fehlermeldung: dann libreoffice-java-common nach Instalieren<br>
sudo aptitude install libreoffice-java-common <br>
https://wiki.ubuntuusers.de/LibreOffice/Erweiterungen/<br>

