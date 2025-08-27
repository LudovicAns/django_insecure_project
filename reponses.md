### ⚠️ Les réponses sont reformulés par IA, mais proviennent bien de ma reflexions et/ou recherche personnelle.

## Réponse 1

- Redirection HTTP vers HTTPS
  ?: (security.W008) Your SECURE_SSL_REDIRECT setting is not set to True. Unless your site should be available over both SSL and non-SSL connections, you may want to either set this setting True or configure a load balancer or reverse-proxy server to redirect all connections to HTTPS.
  - Explication: Sans redirection, le site reste accessible en HTTP, exposant les échanges au risque d’interception.

- Clé secrète (SECRET_KEY)
  ?: (security.W009) Your SECRET_KEY has less than 50 characters, less than 5 unique characters, or it's prefixed with 'django-insecure-' indicating that it was generated automatically by Django. Please generate a long and random value, otherwise many of Django's security-critical features will be vulnerable to attack.
  - Explication: Une clé secrète auto-générée, courte ou peu entropique affaiblit les mécanismes de sécurité (sessions, jetons, salage).

- Cookie CSRF sécurisé
  ?: (security.W016) You have 'django.middleware.csrf.CsrfViewMiddleware' in your MIDDLEWARE, but you have not set CSRF_COOKIE_SECURE to True. Using a secure-only CSRF cookie makes it more difficult for network traffic sniffers to steal the CSRF token.
  - Explication: CSRF_COOKIE_SECURE n’est pas à True, ce qui signifie que le cookie CSRF peut être transmis sur HTTP et donc plus exposé à l’interception réseau.

- Cookie de session sécurisé
  ?: (security.W012) SESSION_COOKIE_SECURE is not set to True. Using a secure-only session cookie makes it more difficult for network traffic sniffers to hijack user sessions.
  - Explication: SESSION_COOKIE_SECURE n’est pas à True, ce qui autorise l’envoi du cookie de session via HTTP et augmente le risque de détournement de session.

## Réponse 2

Le mode DEBUG ne doit pas être activé en production, car il inonderait les logs d’informations potentiellement sensibles 
ou peu utiles, augmentant considérablement la taille des fichiers de logs.

## Réponse 3

Le clickjacking est une attaque qui consiste à charger un site légitime dans une iframe d'un site malveillant.
Par la suite l'attaquant invite la victime à faire des actions sur le site malveillant pensant intéragir avec le site légitime.
L'option `X_FRAME_OPTION` permet d'autoriser ou non l'iframe sur le site.

## Réponse 4

Le script est bloqué par CSP (`"script-src": [SELF]`)

![img.png](img.png)