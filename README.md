# 🎬 Smart TMDb Sync

## 📌 Description
**Smart TMDb Sync** is a Bash script that **automatically synchronizes movies** according to their rating on [TMDb](https://www.themoviedb.org). Only the movies with a **rating greater than or equal to 5** are copied to the target folder.

✅ **Main characteristics**:
- Search of movies in a source folder.
- Automatic analysis of the ratings through the TMDb API.
- Smart filtering (ignores the movies with a rating < 5 or unknown).
- Complete copy of the directory of the validated movie.
- Management of a list of the movies already processed to avoid duplicates.
- Detailed display of the process with live logs.

---

## 🚀 Installation
### 1️⃣ **Install the dependencies** (if not installed):
```bash
sudo apt install jq -y  # Pour Debian/Ubuntu
opkg install jq          # Pour les systèmes basés sur Entware
```

### 2️⃣ **Configure your TMDb API key**
Before running the script, **edit `smart_tmdb_sync.sh`** and replace `XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX` with your TMDb API key:
```bash
nano smart_tmdb_sync.sh
```
```bash
API_KEY="YOUR_TMDB_API_KEY"
```

### 3️⃣ **Run the script**
```bash
bash smart_tmdb_sync.sh
```

---

## ⚙️ Configuration
The script can be configured through internal variables:
- **`SRC_DIR`**: Source directory containing the movies.
- **`DEST_DIR`**: Destination directory of the validated movies.
- **`MIN_RATING`**: Minimum rating threshold to validate a movie (default `5.0`).
- **`PROCESSED_LIST`**: File containing the list of the movies already processed.

You can modify these values directly in `smart_tmdb_sync.sh`.

---

## 📜 Examples of logs
```
🔍 Recherche sur TMDb : "Inception (2010)"
⭐ Résultat TMDb : "Inception (2010)" - Rating: 8.8
✅ [ACCEPTÉ] Copie en cours du film : "Inception (2010)"
sending incremental file list
✅ [Copie réussie] : "/mnt/pve/moviesNFS/Inception (2010)/" -> "/serie_music/movie/Inception (2010)"
```

```
🔍 Recherche sur TMDb : "Movie X (2023)"
⭐ Résultat TMDb : "Movie X (2023)" - Rating: 4.2
⏭️ [IGNORÉ] Rating trop bas ou inconnu pour : "Movie X (2023)"
```

---

## 📌 Future improvements
- Addition of an interactive interface.
- Multi-thread support to speed up the copy.
- Integration of an option to filter by genre.

---

## 📝 License
**Smart TMDb Sync** is distributed under the **MIT** license.

💡 **Contribute**: You can propose improvements by opening an issue or a pull request on GitHub.

🎬 **Developed by [z-server-me](https://github.com/z-server-me)** with ❤️ for movie lovers and automation enthusiasts.

