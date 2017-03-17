# Telepítőfájlok beszerzése
## Operációs rendszer letöltése
Töltse le az Ubuntu Server 14.04.5 verzióját!<br>
32 bites telepítő: <br>
[http://releases.ubuntu.com/14.04/ubuntu-14.04.5-server-i386.iso](http://releases.ubuntu.com/14.04/ubuntu-14.04.5-server-i386.iso) <br>
64 bites telepítő: <br>
[http://releases.ubuntu.com/14.04/ubuntu-14.04.5-server-amd64.iso](http://releases.ubuntu.com/14.04/ubuntu-14.04.5-server-amd64.iso)<br>

## Telepítő scriptek beszerzése

A telepítő scriptek legújabb változatát a [http://www.edutech.hu/ub2untu/installscript.tar](http://www.edutech.hu/ub2untu/installscript.tar) linkről lehet letölteni.<br>
_A telepítő scriptet nem kell előre letölteni. Az alaprendszer telepítése után kerül letöltésre._

# Telepítés menete

## Alaprendszer telepítése

Telepítse fel az alaprendszert a következő beállításokkal: <br>

### Partícionálási javaslat


## Telepítő scriptek letöltése és telepítéshez előkészítése

Indítsa el a telepített rendszert és jelentkezzen be az **rgazda** felhasználóval!

Gépelje be a következő parancsot a telepítőscriptek legfrissebb változatának letöltéséhez:

`wget http://www.edutech.hu/ub2untu/installscript.tar`

A scriptek letöltésre kerülnek az **rgazda** felhasználó mappájába (/home/rgazda)<br>

A telepítő kicsomagolásához gépelje be a következő parancsot:

`tar -xf installscript.tar`

## uB2untu telepítése

A scriptek futtatásához adjon végrehajtási jogot a következő fájloknak:

`chmod +x install.sh update.sh programs.sh `

_vagy_

`chmod +x *.sh`

A telepítés indításához futtassa a következő parancsot:

`sudo ./install.sh`

_Adja meg az **rgazda** felhasználó jelszavát!_


