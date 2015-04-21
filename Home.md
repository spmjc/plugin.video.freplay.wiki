# Pour ajouter une chaine   

## 1. Creer un module pour la chaine dans "Ressources\libs"<BR/>

Le module doit comporter 4 fonctions:<BR/>
<ul>
<li>**list_shows(channel,folder)**: Utilise pour recuperer la liste des menus.  
Channel est toujours renseigne.Folder est un parametre remseigbne a none la 1ere fois et contient votre parametre les fois suivantes.
Retourne un tableau  
**Ligne=[  
channel,  
parameter pour prochain passage dans fonction,  
Titre pour menu,  
image pour menu,  
action effectuee quand clic sur menu]**  
_Dernier parametre : 'folder' : retour dans meme fonctions, 'shows' prochain passage est dans "list_videos"</li>_  
<li>**list_videos(channel,show_URL)**:  
Fonctionne de maniere similaire. Retourne un tableau  
**Ligne=[
channel,
param pour passage dans fonction getvideoURL,
Titre pour menu,
image pour menu,
infoLabels,
'play']**</li>    

<li>**getVideoURL(channel,video_URL)**:  
Retourne l'URL qui devra etre lu par KODI</li>    

<li>**search(channel,keyWord):**</li>    

## 2. Mettre a jour le module utils :  
a-Importer le module de la chaine  
b-globalvar.channels : Ajouter une ligne dans le tableau  
**'tf1': ['TF1', tf1,False] = Nom utilise dans code et pour image, Nom affiche, nom du module, pret pour utilisation**  
c-globalvar.ordered_channels : ajouter une ligne aussi