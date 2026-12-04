

\# =  comment
^ = ergebnsi am line begin. muss immer vorne sein in den ´´
-v = invertetes ergebnis zb
grep -v '^#' /pfad/datei :zeigt alles ohne kommentre in der datei
grep -v '^PASS' /pfad/datei :zeigt alleline die mit PASS beginnen in der datei
-w word option zeigt nur das eizelne gesuchte wort oder zeichensatz
$ : am line end. muss immer hinten sein in den ´´
. ist einzelne wildcard zb 'c.t' . * ist OPTIONAL, also auch null mal alles ab dem * wildcard. falls man mindiestens einmal das zeichen haben will + nehmen. plus dann aber escapen.
um punkt zu suchen escapen mit \
grep -r '/.\*/' /etc/ 
egrep  für extendet regex um nicht kompliziert zu escapen. 
egrep -r '0{3,}' /etc : hier mindistens 3 nullen hintereinander, max wäre nach dem komma
egrep -r '10{,3}' /etc/

egrep -r '10{3}' /etc/

? : zeichen davor kommt ein oder null mal vor. also optional
| or operqator
[] : ein zeichen aus den ranges a-z, 0-9, abz954
? ist der optional operator









