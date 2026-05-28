# Marche à suivre
mv encrypted ../
cd ../

# Déchiffrer les fichiers
for myfile in `cat encrypted`; do echo $myfile; gpg  --pinentry-mode=loopback --passphrase  "MON_MOT_DE_PASSE" --batch --yes --decrypt "$myfile.gpg" >> $myfile; done;

# Supprimer les fichiers chiffres
find ./test-technique -type f -not -path '*/.git/*' -not -name 'encrypted' -name '*.gpg' -delete
