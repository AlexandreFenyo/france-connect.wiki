Welcome to the france-connect wiki!

Mi-2017, les endpoint FranceConnect d'intégration ne supportent plus que TLSv1.2.

Pour résoudre ce problème, un nouveau paramètre de configuration a été créé:

    net.fenyo.franceconnect.config.oidc.tlsversion

    type : chaîne de caractères

    valeur par défaut : TLSv1.2 (version minimale à partir de mi-2017)

    usage : version de TLS à utiliser pour l'invocation des endpoints FranceConnect.
