Welcome to the france-connect wiki!

Mi-2017, les endpoint FranceConnect d'intégration ne supportent plus que TLSv1.2. Or si aucun choix spécifique n'est réalisé par l'application, le choix de la version de TLS utilisée dépend potentiellement de la version de la JVM et du serveur d'application. Pour résoudre ce problème de manière transparente, sans imposer de changer de version JVM ou de serveur d'application, ni d'avoir à les reconfigurer, un nouveau paramètre de configuration a été créé dans KIF :

    net.fenyo.franceconnect.config.oidc.tlsversion

    type : chaîne de caractères

    valeur par défaut : TLSv1.2 (version minimale à partir de mi-2017)

    usage : version de TLS à utiliser pour l'invocation des endpoints FranceConnect.
