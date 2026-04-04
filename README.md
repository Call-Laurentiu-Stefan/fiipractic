<<<<<<< HEAD
# spring



## Getting started

To make it easy for you to get started with GitLab, here's a list of recommended next steps.

Already a pro? Just edit this README.md and make it your own. Want to make it easy? [Use the template at the bottom](#editing-this-readme)!

## Add your files

* [Create](https://docs.gitlab.com/user/project/repository/web_editor/#create-a-file) or [upload](https://docs.gitlab.com/user/project/repository/web_editor/#upload-a-file) files
* [Add files using the command line](https://docs.gitlab.com/topics/git/add_files/#add-files-to-a-git-repository) or push an existing Git repository with the following command:

```
cd existing_repo
git remote add origin https://gitlab.fiipractic.lan/la123/spring.git
git branch -M main
git push -uf origin main
```

## Integrate with your tools

* [Set up project integrations](https://gitlab.fiipractic.lan/la123/spring/-/settings/integrations)

## Collaborate with your team

* [Invite team members and collaborators](https://docs.gitlab.com/user/project/members/)
* [Create a new merge request](https://docs.gitlab.com/user/project/merge_requests/creating_merge_requests/)
* [Automatically close issues from merge requests](https://docs.gitlab.com/user/project/issues/managing_issues/#closing-issues-automatically)
* [Enable merge request approvals](https://docs.gitlab.com/user/project/merge_requests/approvals/)
* [Set auto-merge](https://docs.gitlab.com/user/project/merge_requests/auto_merge/)

## Test and Deploy

Use the built-in continuous integration in GitLab.

* [Get started with GitLab CI/CD](https://docs.gitlab.com/ci/quick_start/)
* [Analyze your code for known vulnerabilities with Static Application Security Testing (SAST)](https://docs.gitlab.com/user/application_security/sast/)
* [Deploy to Kubernetes, Amazon EC2, or Amazon ECS using Auto Deploy](https://docs.gitlab.com/topics/autodevops/requirements/)
* [Use pull-based deployments for improved Kubernetes management](https://docs.gitlab.com/user/clusters/agent/)
* [Set up protected environments](https://docs.gitlab.com/ci/environments/protected_environments/)

***

# Editing this README

When you're ready to make this README your own, just edit this file and use the handy template below (or feel free to structure it however you want - this is just a starting point!). Thanks to [makeareadme.com](https://www.makeareadme.com/) for this template.

## Suggestions for a good README

Every project is different, so consider which of these sections apply to yours. The sections used in the template are suggestions for most open source projects. Also keep in mind that while a README can be too long and detailed, too long is better than too short. If you think your README is too long, consider utilizing another form of documentation rather than cutting out information.

## Name
Choose a self-explaining name for your project.

## Description
Let people know what your project can do specifically. Provide context and add a link to any reference visitors might be unfamiliar with. A list of Features or a Background subsection can also be added here. If there are alternatives to your project, this is a good place to list differentiating factors.

## Badges
On some READMEs, you may see small images that convey metadata, such as whether or not all the tests are passing for the project. You can use Shields to add some to your README. Many services also have instructions for adding a badge.

## Visuals
Depending on what you are making, it can be a good idea to include screenshots or even a video (you'll frequently see GIFs rather than actual videos). Tools like ttygif can help, but check out Asciinema for a more sophisticated method.

## Installation
Within a particular ecosystem, there may be a common way of installing things, such as using Yarn, NuGet, or Homebrew. However, consider the possibility that whoever is reading your README is a novice and would like more guidance. Listing specific steps helps remove ambiguity and gets people to using your project as quickly as possible. If it only runs in a specific context like a particular programming language version or operating system or has dependencies that have to be installed manually, also add a Requirements subsection.

## Usage
Use examples liberally, and show the expected output if you can. It's helpful to have inline the smallest example of usage that you can demonstrate, while providing links to more sophisticated examples if they are too long to reasonably include in the README.

## Support
Tell people where they can go to for help. It can be any combination of an issue tracker, a chat room, an email address, etc.

## Roadmap
If you have ideas for releases in the future, it is a good idea to list them in the README.

## Contributing
State if you are open to contributions and what your requirements are for accepting them.

For people who want to make changes to your project, it's helpful to have some documentation on how to get started. Perhaps there is a script that they should run or some environment variables that they need to set. Make these steps explicit. These instructions could also be useful to your future self.

You can also document commands to lint the code or run tests. These steps help to ensure high code quality and reduce the likelihood that the changes inadvertently break something. Having instructions for running tests is especially helpful if it requires external setup, such as starting a Selenium server for testing in a browser.

## Authors and acknowledgment
Show your appreciation to those who have contributed to the project.

## License
For open source projects, say how it is licensed.

## Project status
If you have run out of energy or time for your project, put a note at the top of the README saying that development has slowed down or stopped completely. Someone may choose to fork your project or volunteer to step in as a maintainer or owner, allowing your project to keep going. You can also make an explicit request for maintainers.
=======
# FP04 - Containerization and Configuration Management

## Configuraton Management

### Exerciții


1. Instalați Ansible pe mașina `gitlab.fiipractic.lan`.

    ```bash
    dnf install epel-release
    dnf install ansible
    ```

2. Verificați dacă instalarea a avut loc cu succes.

    ```bash
    ansible --version
    ```
3. Creați un folder nou numit `Ansible`, iar în interiorul acestuia un fișier numit `inventory.ini` cu următorul conținut:

    ```ini
    [app]
    app.fiipractic.lan
    [gitlab]
    gitlab.fiipractic.lan
    ```
Acesta va juca rol de inventar pentru Ansible.

4. Generați o cheie de SSH pe mașina `gitlab.fiipractic.lan` (vedeți instrucțiunile de la prima sesiune).

5. Adăugați cheia publică de SSH de pe mașina `gitlab.fiipractic.lan` pe mașina `app.fiipractic.lan` si pe `gitlab.fiipractic.lan` (vedeți instrucțiunile de la prima sesiune).

6. Verificați dacă vă puteți conecta prin SSH de pe mașina `gitlab.fiipractic.lan` pe mașina `app.fiipractic.lan`.

    ```bash
    ssh root@app.fiipractic.lan
    ```

    > 📝 **Notă:** Pentru a vă putea conecta utilizând adresa `app.fiipractic.lan`, aceasta trebuie să fie trecută în `/etc/hosts` pe mașina `gitlab.fiipractic.lan`. În cazul în care primiți eroarea `No route to host`, verificați conținutul fișierul `/etc/hosts`. Dacă este nevoie, adăugați o intrare pentru `app.fiipractic.lan`:
    >
    >```bash
    >echo "192.168.100.10 app.fiipractic.lan" >> /etc/hosts
    >```

7. Verificați dacă puteți ajunge la mașini utilizând Ansible:

    ```bash
    ansible all -i inventory.ini -m ping
    ```
### Ansible Playbook

1. În interiorul directorului creat anterior, descărcați fișierul [playbook.yml](playbook.yml) din acest repo.

Acest playbook vă va instala `docker` pe ambele mașini (`app.fiipractic.lan` și `gitlab.fiipractic.lan`).

2. Rulați playbook-ul:

    ```bash
    ansible-playbook -i inventory.ini playbook.yml
    ```

3. Verificați dacă serviciul `docker` ruleaza pe mașina `gitlab.fiipractic.lan`:

    ```bash
    systemctl status docker.service 
    ```

 4. Intrați pe mașina `app.fiipractic.lan` și verificați dacă  serviciul `docker` rulează.


## Containerization

> ❗ **Atenție** : Nu este necesar să instalați manual Docker pe mașina `gitlab.fiipractic.lan` dacă ați efectuat pașii din secțiunea anterioară.

<details>
<summary><b>Instalare manuală Docker</b></summary>
<h3>Instalare Docker</h3>

1. Adăugați repository-ul pentru Docker pe mașina virtuală:
    
    ```bash
    sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
    ```

2. Instalați pachetele necesare:
    ```bash
    sudo dnf -y install docker-ce docker-ce-cli containerd.io docker-compose-plugin
    ```

3. Porniți serviciul Docker și setați-l pe `enable` pentru a se deschide odată cu mașina virtuală.
    ```bash
    sudo systemctl --now enable docker
    ```

4. Verificați dacă serviciul Docker rulează pe mașina voastră. Pentru a verifica starea serviciului puteți rula comanda: 
    ```bash
    systemctl status docker.service
    ````

Sau pur și simplu puteți utiliza una din comenzile prezentate în partea teoretică: `docker images` sau `docker ps`

> 📝 **Notă:** Aceste comenzi nu vă vor afișa nimic momentan, pentru că nu aveți încă imagini salvate local sau containere care rulează. Vrem doar să vedem că aceste comenzi nu returnează `Command 'docker' not found`)

</details>

-------------
## Exerciții

> 📝 **Notă:** Următoarele exerciții vor fi efectuate pe mașina `app.fiipractic.lan`.

1. Rulați comanda `docker pull nginx` pentru a descărca ultima imagine de `nginx` de pe [Docker Hub](https://hub.docker.com/).

2. Verificați dacă imaginea a fost salvată local.

3. Utilizând imaginea descărcata anterior, porniți un container cu numele `container_nginx` și mapați portul 80 de pe container la portul 8080 de pe mașina virtuală. 
    ```bash
    docker run --name container_nginx -p 8080:80 -d nginx
    ```
    ```
    Opțiunile:
    --name          Specifică numele pe care îl va avea containerul. În cazul de față va fi container_nginx.
    -p              Mapează portul 80 (TCP) de pe container la portul 8080 de pe host.
    -d              Rulează în modul 'detach', adică va porni containerul în mod normal dar procesul respectiv va fi trimis în background.
    ```

    > ❗ **Atenție**  
    >Dacă vreți să rulați încă o dată comanda anterioară și nu schimbați numele containerului, veți primi o eroare:
    >```
    >docker: Error response from daemon: Conflict. The container name "/container_nginx" is already in use'
    >```
    >Două containere nu pot avea același nume. Ori redenumiți containerul pe care vreți să îl creați, ori îl ștergeți pe cel există deja.

    > 📝 **Notă**  
    >Aceeași eroare o veți primi și în cazul în care rulați mai întâi comanda `docker stop <container_name>` iar apoi porniți un container cu același nume. 
    >Acest lucru se întâmplă deoarece containerul încă există. Îl puteți vizualiza cu `docker ps -a`. Pentru a scăpa de această eroare trebuie să procedați în mod similar, redenumiți noul container sau îl ștergeți pe cel care există deja.

4. În acest moment aveți un container care rulează. Îi puteți vedea starea cu `docker ps`. 

    Puteți intra în container cu `docker exec -it container_nginx /bin/bash`. Încercați să vedeți ce puteți face în acest environment și ce nu.

    Ca să ieșiți din container folosiți comanda `exit`.

Avem 2 metode pentru a verifica faptul că server-ul nostru cu `nginx` rulează:
1. De pe mașina `app.fiipractic.lan` rulați `curl -v localhost:8080`;

2. Intrați în browser de pe mașina gazdă și accesați link-ul [http://192.168.100.10:8080](http://192.168.100.10:8080).

## Docker volumes

1. Pe mașina `app.fiipractic.lan`, creați un director nou cu numele `Nginx`.

2. În acest director copiați fișierele `index.html` și `nginx.conf`, împreună cu cheia privată și certificatul SSL de la sesiunea anterioară.

3. Utilizând imaginea de `nginx` de la secțiunea anterioară, ridicați un container cu numele `container_nginx_2` și adăugați fișierele copiate anterior în locațiile specifice ale acestora utilizând volume Docker.

    Exemplu:

    ```bash
    docker run -v nginx.conf:/etc/nginx/nginx.conf -v index.html:/var/www/example/index.html [...]
    ```
    > ❗ **Atenție**: De data aceasta va trebui să mapați portul 443 al containerului la portul 8443 al mașinii virtuale.

## Springboot App - Dockerfile

1. Pe mașina `app.fiipractic.lan`, creați un director nou cu numele `Docker`.

2. Descărcați folderul [springboot](springboot) din acest repo în directorul `Docker` creat anterior.

2. Tot în interiorul acestui director, creați un fișier nou cu numele `Dockerfile` în care adăugați conținutul fișierului [Dockerfile](Dockerfile) din acest repo.

4. Creați o nouă imagine de Docker cu ajutorul comenzii: 
    ```bash
    docker build -t fiipractic_springboot:1.0 .
    ```
5. Ridicați un container cu imaginea creată anterior. De această data va trebui insă să mapați portul 8080 al containerului la portul 8080 al mașinii virtuale (deoarece aplicația rulează pe portul 8080).

    > ❗ **Atenție**
    >Nu veți putea mapa același port 8080 la 2 containere diferite. Va fi nevoie mai întâi să îl opriți pe cel care are deja acel port mapat.

6. Verificați dacă containerul cu aplicația de springboot rulează. 

    Dacă nu rulează, îl puteți vedea cu `docker ps -a`; Dacă starea lui este "`Exited (1)`", trebuie să verificați cu `docker logs <container_name>` motivul pentru care acesta s-a oprit.

7. Accesați pagina Web - [http://app.fiipractic.lan:8080](http://app.fiipractic.lan:8080).

----------------
## Extra

### Ansible

1. Creați un playbook de Ansible numit `common.yaml` care să îndeplinească următoarele sarcini:
    - Să dezactiveze permanent `firewalld` pe ambele mașini virtuale.
    - Să seteze fusul orar pe Europe/Bucharest pe ambele mașini virtuale.
    - Să instaleze Root CA-ul creat în sesiunea anterioară pe ambele mașini virtuale.
    - Să instaleze `htop` pe ambele mașini virtuale.
    - Să seteze `PermitRootLogin` pe `prohibit-password` în `/etc/ssh/sshd_config` pe ambele mașini virtuale.
    - Să seteze `PasswordAuthentication` pe `no` în `/etc/ssh/sshd_config` pe ambele mașini virtuale.
    - Să seteze `SELINUX` pe `disabled` în `/etc/sysconfig/selinux` pe ambele masini virtuale.

### Docker Best Practices

Pornind de la Dockerfile-ul furnizat în cadrul laboratorului, realizați următoarele modificări:
1. Implementați un multi-stage build pentru a reduce dimensiunea imaginii finale. Scopul este să păstrați în imaginea finală doar fișierele necesare pentru rulare.
2. Configurați aplicația să ruleze ca un non-root user.
3. Aplicați limitări de resurse (CPU și memorie) asupra containerului, astfel încât să preveniți consumul excesiv de resurse pe host.

### Docker Compose

1. Pornind de la imaginea creată în secțiunea `Springboot App - Dockerfile` și de la exercițiul din secțiunea `Docker volumes`, scrieți un fișier `docker-compose` care să vă ridice cele trei containere ( 2x Springboot + 1x Nginx) (vedeți mai multe detalii [aici](https://docs.docker.com/compose/))

    > ❗ **Atenție:** Nu uitați faptul că nu puteți mapa același port al mașinii virtuale la mai multe containere !
    
    > ❗ **Atenție:** Doar portul de nginx trebuie mapat pe host, accesul la aplicatiile de springboot se va face exclusiv prin nginx

2. Pentru fiecare container cu aplicația de `springboot`, introduceți din `docker-compose` o valoare pentru variabila de environment `MY_VAR`.

#### Reverse Proxy

1. Asemănător cu sesiunea anterioară, configurați `nginx` ca un reverse proxy pentru a ajunge la aplicațiile `springboot` prin 2 rute diferite ( sau domenii ). 

   Exemplu:

    ```
    https://app.fiipractic.lan/spring1 -> primul container cu springboot
    https://app.fiipractic.lan/spring2 -> al doilea container cu springboot
    ```


    > ❗ **Atenție:** Aplicația de springboot rulează pe portul 8080 în container.

#### Load Balancer

1. Configurați `nginx` ca un load balancer, pentru a distribui traficul către aplicațiile de `springboot`. 

    > 📝 **Notă**  
    >In browser dați refresh de câteva ori. Sesizați ca ocazional mesajul trimis de aplicație se va schimba in funcție de containerul pe care ajunge request-ul

> 📝 **Notă**  
>Puteți inlocui aplicația de `springboot` cu orice proiect personal
>>>>>>> a545162 (initial commit)
