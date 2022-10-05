Welcome to the inkscape-hyphenation wiki!

O principal objective desse projeto é tentar adiconar o suporte à hifenização em Português do Brasil ao inkscape. 

Estou propenso a usar a biblioteca langdetect do python e adiconar a mesma como dependência já que a mesma é bem simples de se trabalhar:

```python
>>> from langdetect import detect
>>> detect("War doesn't show who's right, just who's left.")
'en'
>>> detect("Ein, zwei, drei, vier")
'de'
```

O arquivo que faz a detecção da linguagem é **langdetect.py**

Para instalar a referida biblioteca basta fazer:

```bash
pip install --user langdetect
```




