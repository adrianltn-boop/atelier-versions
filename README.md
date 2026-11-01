# atelier-versions

Versions telechargeables de Mon Atelier. Aucun code source, aucune cle.

Chaque publication porte une etiquette apk-NN et l'APK signe correspondant.
L'application interroge ce depot pour savoir si une version plus recente
existe.

Une publication est datee par le commit que son etiquette designe, et non
par sa date de parution. Les etiquettes posees sur le commit initial
portent donc toutes la meme date, et GitHub les classe au hasard : au-dela
de trente publications, la plus recente pouvait tomber hors de la fenetre
interrogee. Les nouvelles publications sont posees sur un commit neuf,
pour arriver en tete.
