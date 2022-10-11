### ATTENTION / WARNING

La procédure efface complètement le disque target et donc soyez bien sûr de ce que vous faîtes.

La procédure d'installation est ultra simple car il suffit techniquement de faire un "dd" de la distibution vers le disque et de redémarrer.
La méthode ci-après reviens au même mais via les outils graphiques

1. Fabriquez vous une clé bootable Free-Solutions OS
2. Bootez cette clé en choisissant au Boot "Persistant to RAM" 
3. Lancez l'utilitaire de création de clé USB Dans le menu "configuration du système" barre du bas.
    - Choisissez via URL avec l'URL de la distribution
    - Choisissez le disque Interne comme device cible avec balena etcher. Attention le disque dur est souvent caché il faut cliquer sur le triangle "hidden devices" Puis choisir et confirmer
    - Lancez le flash du disque
4. Shutdown, arrêt, et on retire la clé
5. Boot, Demarrez Free Solutions OS avec les options de défaut, rien à faire
6. Après démarrage vous constaterez que l OS occupe les premier 32GB du disque, le reste étant monté et disponible sous /data

Conclusion : Il ne faut que 10mn environ pour installer, aucun setting est nécessaire, la PC est directement utilisable dès le premier boot


