Modificar el funcionament del memori situat a pi_3 perquè tingui en compte el número de
cartes configurades a les opcions: Per fer això he creat una variable que rescata aquests valors i els té com a atributs privats. 

Fer que les cartes inicialment estiguin mostrant l’ítem i passat un temps es posin en Back: Simplement amb un booleà indico quan encara no s'ha iniciat el joc i mostro les cartes fins que el setTimeout finalitza. Depenent de la dificultat, el temps que es mostren varia. 

Modificar el funcionament del memori situat a pi_3 perquè tingui en compte la dificultat: Per tenir en compte la dificultat he creat una funció que, de la mateixa manera que en el primer apartat, rescata el valor marcat en la dificultat de les opcions del joc i l'utilitzo per donar un valor diferent a cada dificultat. Després només he hagut de canviar el valor de l'última línia (20) que marcava una dificultat lineal per la variable 'dificultat'.