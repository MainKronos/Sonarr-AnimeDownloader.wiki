# def find
Utilizza le API interne ad Animeworld per ricercare un anime.
```python
def find(keyword: str) -> Optional[Dict]
```
- `keyword`: Il nome dell'anime o una porzione di esso.
```python
return {
  name: str, # Nome dell'anime trovato
  link: str # Link dell'anime trovato
}
```