# Profile-Static-Website
Profile Static Website - https://splk.in

One page of plain HTML and CSS, with no build step. `index.html`, `main.css` and the `img/` folder are all the live site uses; the larger files in `image/` are the originals.

Preview it locally with `python3 -m http.server` and open http://localhost:8000.


## Deploy on your server on apache2
* apt-get install apache2
* cp -r index.html main.css favicon.png img /var/www/html/


## Deploying GitHub pages directly to custom domain

Troubleshooting and References
* https://stackoverflow.com/questions/69260922/unable-to-enforce-https-for-github-pages-with-godaddy-domain
* https://nikhilshares.medium.com/publishing-github-page-website-on-a-custom-domain-with-https-enforcement-c034e1e53415#:~:text=Source%3A%20Github%20Help-,2.,correctly%20configure%20your%20custom%20domain.
* https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/troubleshooting-custom-domains-and-github-pages
* https://github.blog/2018-05-01-github-pages-custom-domains-https/


Extra References:
* https://community.godaddy.com/s/question/0D53t00006VmUUCCA3/why-do-i-have-this-cname-record-domainconnect
* 