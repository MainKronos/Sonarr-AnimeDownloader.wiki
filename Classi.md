# **class** Anime

**Attributes:**

- `link`: Link dell'anime.
- `html`: Pagina web di Animeworld dell'anime.

**Methods:**

- [`getName`](#getname): Ottiene il nome dell'anime.
- [`getTrama`](#gettrama): Ottiene la trama dell'anime.
- [`getInfo`](#getinfo): Ottiene le informazioni dell'anime.
- [`getEpisodes`](#getepisodes): Ottiene tutti gli episodi dell'anime.

<hr>

### getName

Ottiene il nome dell'anime.
```python
def getName() -> str:
```
```python
return str # nome dell'anime
```

### getTrama
Ottiene la trama dell'anime.

```python
def getTrama() -> str:
```
```python
return str # trama dell'anime
```

### getInfo
Ottiene le informazioni dell'anime.

```python
def getInfo() -> Dict[str, str]:
```
```python
return {
 'Categoria': str,
 'Audio': str,
 'Data di Uscita': str,
 'Stagione': str,
 'Studio': str,
 'Genere': List[str],
 'Voto': str,
 'Durata': str,
 'Episodi': str,
 'Stato': str,
 'Visualizzazioni': str
}
```

### getEpisodes
Ottiene tutti gli episodi dell'anime.

```python
def getEpisodes() -> List[Episodio]
```
```python
return [
  Episodio, # Classe Episodio
  ...
]
```

# **class** Episodio

**Attributes:**

- `number`: Numero dell'episodio.
- `links`: Lista dei server in cui è hostato l'episodio.  

**Methods:**

- [`download`](#download): Scarica l'episodio dal primo server della lista links.

<hr>

### download

Scarica l'episodio dal primo server della lista links.

- `title`: Nome con cui verrà nominato il file scaricato.
- `folder`: Posizione in cui verrà spostato il file scaricato.

```python
def  download(title: Optional[str]=None, folder: str='') -> bool
```
```python
return bool # File scaricato
```

# **class** Server

**Attributes:**

- `link`: Link del server in cui è hostato l'episodio.
- `Nid`: ID del server.
- `name`: Nome del server.
- `number`: Numero dell'episodio.

**Methods:**

- [`download`](#download): Scarica l'episodio.

<hr>

### download

Scarica l'episodio dal primo server della lista links.

- `title`: Nome con cui verrà nominato il file scaricato.
- `folder`: Posizione in cui verrà spostato il file scaricato.

```python
def  download(title: Optional[str]=None, folder: str='') -> bool
```
```python
return bool # File scaricato
```