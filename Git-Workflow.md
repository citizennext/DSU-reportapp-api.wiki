## Despre GIT
Git este un proiect open source, activ întreținut, inițial dezvoltat în 2005 de către Linus Torvalds, faimosul creator al kernel-ului sistemului de operare Linux. Un număr uluitor de proiecte software se bazează pe Git pentru controlul versiunii, inclusiv proiecte comerciale și open source. Având o arhitectură distribuită, Git este un exemplu de DVCS (sistem distribuit de control al versiunii). In loc să aibă un singur loc pentru istoricul versiunii complete a software-ului, așa cum se întâmplă în sistemele de control al versiunilor, cum ar fi CVS sau Subversion (cunoscut și sub numele de SVN), în Git, copia de lucru a fiecărui dezvoltator al codului este de asemenea un depozit care poate conține istoricul complet al tuturor modificărilor. Pe lângă faptul că este distribuit, Git a fost proiectat pentru performanță, securitate și flexibilitate.

Acest flux de lucru (workflow) este derivat de la ideea lui Vincent Driessen -> [nvie](http://nvie.com/posts/a-successful-git-branching-model/). Fluxul de lucru definește un model strict de ramificare proiectat în jurul lansării proiectului și utilizează în continuare un depozit central ca centru de comunicare pentru toți dezvoltatorii. De asemenea, ca și în celelalte fluxuri de lucru, dezvoltatorii lucrează la nivel local și trimit (push) branch-urile la repo-ul central. Singura diferență este structura ramificată a proiectului.

## Branches
### Historical Branches
![Historical branches](https://github.com/civictechro/DSU-reportapp-api/blob/master/wiki/hist_branches.png)
În loc de o singură ramură principală, acest flux de lucru utilizează **două ramuri** pentru a înregistra istoricul proiectului. Ramura **master** stochează istoricul oficial al lansării - de fapt, site-ul live, iar ramura **staging** servește ca o ramură de integrare - progresul dezvoltarii. Este, de asemenea, convenabil să etichetați toate commit-urile din ramura master cu un număr de versiune (tag).

Restul acestui flux de lucru se învârte în jurul distincției dintre aceste două ramuri.

### Feature Branches
![Feature branches](https://github.com/civictechro/DSU-reportapp-api/blob/master/wiki/feat_branches.png)
Fiecare "feature" nou ar trebui să se afle în ramura proprie, care poate fi trimisa (push) la depozitul central pentru backup/colaborare. Dar, în loc de a ramifica de la ramura **master**, ramurile "feature" folosesc **staging** ca ramură părinte. Când un "feature" este finalizat, acesta se reuneste cu părintele, după o solicitare "pull-request". Ramurile "feature" nu trebuie să interacționeze direct cu ramura master.

Metode Git:
* branch off: staging
* merge into: staging
* naming convention: feature/<issue name from Github> (ex SIW-number)
* Github issue label: enhancement or bug

### Release Branches
![Release Branches](https://github.com/civictechro/DSU-reportapp-api/blob/master/wiki/release_branches.png)
Odată ce rmaura **staging** a dobândit suficiente "features" pentru o lansare, veți fi nevoiți să vă creati o ramură de lansare - **release**. Crearea acestei ramuri inițiază următorul ciclu de lansare, astfel încât după acest punct nu pot fi adăugate noi "features" - în această ramură ar trebui să meargă numai corecții de erori, generarea de documente și alte activități orientate spre lansare. Odată ce este gata livrare și "pull-request" este aprobat, versiunea adaugata (merge) în master și etichetată (tag) cu un număr de versiune. În plus, ar trebui să fie adaugată (merge back) și în "staging", care ar fi putut progresa de la intierea lansării.

Metode Git:
* branch off: staging
* merge into: master and staging
* naming convention: release/<issue name from Github> (ex SIW-number)
* Github issue label: milestone

### Hotfix Branches
![Hotfix Branches](https://github.com/civictechro/DSU-reportapp-api/blob/master/wiki/hotfix_branches.png)
Ramurile de "hotfix" sunt folosite pentru a lansa rapid versiuni de producție, după corecția unor erori. Aceasta este singura ramură care ar trebui să fie desprinsă (fork) direct din **master**. Imediat ce corecția erori este finalizată și testată, aceasta ar trebui să fie adăugată (merge) atât în **master**, cât și în **staging**, iar ramura **master** trebuie să fie etichetată cu un număr de versiune actualizat.

Având o ramură dedicată pentru remedierile de erori, lasa dezvoltatorii sa creeze noi ramuri de lucru, fără a întrerupe restul fluxului de lucru sau în așteptarea următorului ciclu de lansare.

Metode Git:
* branch off: master
* merge into: master and staging
* naming convention: hotfix/<issue name from Github> (ex SIW-number)
* Github issue label: bug