En particiones NTFS tenemos el journal:

$LogFile es como una captura de paquetes completa : detallada pero con gran cantidad de datos.

$UsnJrnl es similar a los registros de NetFlow : menos detallados pero cubren un período de tiempo más largo.
Con MFTEcmd.exe podemos abrir estos archivos y leer sus log: 

Ejemplo de investigación de exfiltración de ficheros ya borrados y subidos a un drive con otro nombre:
 extraemos el archivo de: 
/img_cfreds-data-leakage_pc.E01/vol_vol3/$Extend/$UsnJrnl:$J

{"Name [secret_project]_final_meeting.pptx","Extension":".pptx","EntryNumber":71719,"SequenceNumber":4,"ParentEntryNumber":71686,"ParentSequenceNumber":14,"ParentPath":"","UpdateSequenceNumber":59814352,"UpdateTimestamp":"2015-03-24T13:52:35.7085973+00:00","UpdateReasons":"RenameOldName","FileAttributes":"Archive","OffsetToData":59814352,"SourceFile":".\\$UsnJrnl_$J"}

{"Name":"do_u_wanna_build_a_snow_man.mp3","Extension":".mp3","EntryNumber":71719,"SequenceNumber":4,"ParentEntryNumber":71686,"ParentSequenceNumber":14,"ParentPath":"","UpdateSequenceNumber":59814488,"UpdateTimestamp":"2015-03-24T13:52:35.7085973+00:00","UpdateReasons":"RenameNewName","FileAttributes":"Archive","OffsetToData":59814488,"SourceFile":".\\$UsnJrnl_$J"}
