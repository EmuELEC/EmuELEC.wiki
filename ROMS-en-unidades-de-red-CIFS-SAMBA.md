EmuELEC puede montar las ROMS desde una carpeta compartida de Windows o desde un almacenamiento conectado en red (NAS) que implemente el protocolo de red SMB/CIFS de Microsoft.

Para montar los recursos compartidos CIFS/SAMBA de forma permanente, siga estos pasos:

1. Conéctese por SSH a su sistema EmuELEC y vaya a la carpeta **/storage/.config/system.d**
2. Si desea montar una carpeta remota que contenga roms del sistema **amiga**, asegúrese de que la carpeta local /storage/roms/amiga exista y esté vacía.
3. Para este caso específico del sistema **amiga**, debe crear en **/storage/.config/system.d** un archivo de texto llamado **storage-roms-amiga.mount** (ya que se montará en **/storage/roms/amiga**)
4. El contenido de este archivo es el siguiente (en el ejemplo, el NAS o Windows que comparte las roms tiene la siguiente dirección: **//MIWINDOWS/roms/amiga**)
```
[Unit]
Description=Mounting Amiga folder on samba
Requires=network-online.service
After=network-online.service
Before=kodi.service

[Mount]
What=//MIWINDOWS/roms/amiga
Where=/storage/roms/amiga
#La siguiente opción podría no ser necesaria si su recurso compartido CIFS / SAMBA se comparte públicamente sin requerir ninguna credencial
Options=username=NOMBRE_USUARIO,password=CONTRASEÑA
Type=cifs

[Install]
WantedBy=multi-user.target
```
Hay un archivo de muestra en **/storage/.config/system.d/cifs.mount.sample** que explica el significado de cada línea.

5. Para habilitar el recurso compartido CIFS/SAMBA, escriba el siguiente comando: `systemctl enable storage-roms-amiga.mount` y `systemctl start storage-roms-amiga.mount`

Puede verificar si se ha montado correctamente la unidad compartida ejecutando `systemctl status storage-roms-amiga.mount`

Si el recurso compartido no está montado (está inactivo), puede intentar reiniciarlo con `systemctl restart storage-roms-amiga.mount` o reiniciando EmuELEC.

Una vez que se monta el recurso compartido, puede ver todas las roms compartidas en **//MIWINDOWS/roms/amig**a disponibles en **/storage/roms/amiga**

6. EmulationStation (ES) y Retroarch (RA) verán y tratarán **/storage/roms/amiga** como una carpeta local. Después de actualizar la lista de juegos (MENÚ PRINCIPAL-> CONFIGURACIÓN DE JUEGOS-> ACTUALIZAR LISTAS DE JUEGOS), todas las roms compartidas en el recurso CIFS/SAMBA **//MIWINDOWS/roms/amiga **se mostrarán en ES o RA.