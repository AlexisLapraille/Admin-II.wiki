```
version: "3.3"
services:

  # DMZ
  soa-externe:
    image: ubuntu/bind9
    ports:
      - 53:53/udp
      - 53:53/tcp
    volumes:
      - ./DMZ/DNS/named.conf:/etc/bind/named.conf
      - ./DMZ/DNS/db.l2-7.ephec-ti.be:/etc/bind/db.l2-7.ephec-ti.be
      - ./DMZ/DNS/db.51.75.203:/etc/bind/db.51.75.203
    command: named -g
    container_name: soa-externe
    networks:
      DMZ_NET:
        ipv4_address: 172.16.129.2

  web:
    build: ./DMZ/Web
    volumes:
      - ./DMZ/Web/default/index.html:/var/www/html/index.html
      - ./DMZ/Web/www.html:/var/www/www.l2-7.ephec-ti.be/index.html
      - ./DMZ/Web/b2b.php:/var/www/b2b.l2-7.ephec-ti.be/index.php
      - ./DMZ/Web/intranet.php:/var/www/intranet.woodytoys.lab/index.php
      - ./DMZ/Web/b2b.l2-7.ephec-ti.be.conf:/etc/apache2/sites-available/b2b.l2-7.ephec-ti.be.conf
      - ./DMZ/Web/www.l2-7.ephec-ti.be.conf:/etc/apache2/sites-available/www.l2-7.ephec-ti.be.conf
      - ./DMZ/Web/intranet.woodytoys.lab.conf:/etc/apache2/sites-available/intranet.woodytoys.lab.conf
    links:
      - db:database
    ports:
      - 80:80
      - 443:443
    container_name: web
    command: bash -c "docker-php-ext-install mysqli && docker-php-ext-enable mysqli && a2ensite b2b.l2-7.ephec-ti.be.conf && a2ensite www.l2-7.ephec-ti.be.conf && a2ensite intranet.woodytoys.lab.conf && service apache2 start && tail -f /dev/null"
    networks:
      DMZ_NET:
        ipv4_address: 172.16.129.3

  db:
    image: mysql:5.7
    #mysql -u root -p
    expose:
      - 3306
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: woodytoys
    volumes:
      - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql
      # - ./database/my.cnf:/etc/mysql/my.cnf
    networks:
      DB_NET:
        ipv4_address: 172.16.128.2
    container_name: db


  # Trusted zone
  soa-interne:
    image: ubuntu/bind9
    expose:
      - 53/udp
      - 53/tcp
    volumes:
      - ./trusted-zone/DNS/named.conf:/etc/bind/named.conf
      - ./trusted-zone/DNS/db.l2-7.ephec-ti.be:/etc/bind/db.l2-7.ephec-ti.be
      - ./trusted-zone/DNS/db.woodytoys.lab:/etc/bind/db.woodytoys.lab
      - ./trusted-zone/DNS/db.10.0.0:/etc/bind/db.10.0.0
    command: named -g
    container_name: soa-interne
    networks:
      SECURED_NET:
        ipv4_address: 172.16.130.2

  # Internal network
  atelier:
    image: alpine
    command: ash -c "apk update && apk upgrade && apk add lynx bind-tools busybox-extras mysql && echo -e 'search ephec.be\nnameserver 172.16.130.2\noptions edns0 trust-ad ndots:0' > /etc/resolv.conf && tail -f /dev/null"
    container_name: atelier
    networks:
      USER_NET:
        ipv4_address: 172.16.131.2

  test:
    image: alpine
    command: ash -c "apk update && apk upgrade && apk add lynx bind-tools busybox-extras mysql && echo -e 'search ephec.be\nnameserver 172.16.130.2\noptions edns0 trust-ad ndots:0' > /etc/resolv.conf && tail -f /dev/null"
    container_name: atelier
    networks:
      USER_NET:
        ipv4_address: 172.16.131.3

  compta:
    image: alpine
    command: ash -c "apk update && apk upgrade && apk add lynx bind-tools busybox-extras mysql && echo -e 'search ephec.be\nnameserver 172.16.130.2\noptions edns0 trust-ad ndots:0' > /etc/resolv.conf && tail -f /dev/null"
    container_name: atelier
    networks:
      USER_NET:
        ipv4_address: 172.16.131.4
  
    direction:
    image: alpine
    command: ash -c "apk update && apk upgrade && apk add lynx bind-tools busybox-extras mysql && echo -e 'search ephec.be\nnameserver 172.16.130.2\noptions edns0 trust-ad ndots:0' > /etc/resolv.conf && tail -f /dev/null"
    container_name: atelier
    networks:
      USER_NET:
        ipv4_address: 172.16.131.5


networks:
  DMZ_NET:
    ipam:
      driver: default
      config:
        - subnet: 172.16.129.0/24
  DB_NET:
    ipam:
      driver: default
      config:
        - subnet: 172.16.128/24
  SECURED_NET:
    ipam:
      driver: default
      config:
        - subnet: 172.16.130.0/24
  USER_NET:
    ipam:
      driver: default
      config:
        - subnet: 172.16.131.0/24
```
