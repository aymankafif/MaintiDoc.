# MaintiDoc

Assistant documentaire pour techniciens de maintenance. Il retrouve une information dans des manuels, des procédures et des fiches d'alarmes, puis répond en citant le fichier et la page. Plus tard, il pourra consulter l'historique des interventions via MCP et préparer un ticket, validé par un humain.

Exemple de question : « Que signifie le voyant orange sur le compresseur ? »

## Corpus
Documents fictifs créés pour le projet, avec du texte, des tableaux et des figures, sur deux familles d'équipements :
- compresseurs d'air CA-300 : manuel, fiche d'alarmes, procédure de remplacement du filtre
- pompes centrifuges PC-200 : manuel

Le voyant orange n'a pas le même sens sur les deux équipements (entretien à prévoir sur le compresseur, palier trop chaud sur la pompe), pour vérifier que la recherche ne les confond pas. Les PDF sont dans le dossier `data/`.

## Installation
Prévoir Python, Docker et Ollama. Depuis la racine du projet, dans PowerShell :

~~~powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
ollama pull qwen3-embedding:0.6b
ollama pull qwen3.5:4b
~~~

Copier `.env.example` vers `.env` et renseigner `POSTGRES_PASSWORD` avec un mot de passe local. Puis démarrer Docker et Ollama, et lancer :

~~~powershell
docker compose -p maintidoc up -d --wait
.\.venv\Scripts\python.exe scripts\indexer.py
.\.venv\Scripts\python.exe scripts\figures.py
~~~

PostgreSQL (avec pgvector) écoute sur `127.0.0.1:55432`. Docker conserve les données dans un volume. Relancer un script remplace les résultats du même PDF.

## Utilisation
Poser une question en ligne de commande :

~~~powershell
.\.venv\Scripts\python.exe scripts\question.py "Que signifie le voyant orange sur le compresseur ?"
~~~

Ou ouvrir l'interface Streamlit :

~~~powershell
.\.venv\Scripts\python.exe -m streamlit run scripts/app.py
~~~

Puis aller sur http://127.0.0.1:8501, choisir ou charger un PDF (20 Mo maximum), poser une question et cliquer sur **Rechercher la réponse**. La réponse indique le fichier et la page.

L'agent LangChain choisit lui-même où chercher : dans le texte, les tableaux ou les figures.

## Tester la recherche de figures
~~~powershell
.\.venv\Scripts\python.exe scripts\figures.py --question "Où se trouve le filtre à air ?"
~~~

La commande affiche les figures les plus proches, avec leur page et leur description.

## Tests
Les tests de régression fonctionnent sans PostgreSQL ni Ollama :

~~~powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
~~~

## Organisation des fichiers
- `data/` : les PDF du corpus
- `scripts/indexer.py` : extraction avec LlamaIndex, embeddings et stockage dans pgvector
- `scripts/figures.py` : encodage des images avec CLIP et descriptions textuelles
- `scripts/question.py` : questions-réponses avec l'agent LangChain et Qwen via Ollama
- `scripts/app.py` : interface Streamlit
- `tests/` : tests de régression
- `extraits/` : images et tableaux extraits (créé automatiquement)
- `compose.yaml` : PostgreSQL avec pgvector

## Avancement de la première partie
- [x] Corpus de documents de maintenance
- [x] Extraction et indexation dans pgvector
- [x] Traitement des figures avec CLIP
- [x] Questions-réponses avec Qwen via Ollama
- [x] Interface Streamlit
- [x] Agent LangChain

La suite du projet prévoit le fine-tuning, l'orchestration avec MCP, puis les clients Web et Telegram ou Discord, la sécurité et le déploiement.

## Limites
Aide documentaire uniquement : le système ne pilote aucun équipement et ne remplace pas un technicien habilité. Les documents sont fictifs.