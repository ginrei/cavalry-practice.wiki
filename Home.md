## Tips

### 連番PNGからアニメーションgifへの変換
agifへの変換は[gifski](https://gif.ski)が心持ちが良い。パレットの取捨に品がある。
brewで入れられるのでMacにやさしい。


`gifski -o out.gif Rendered.**.png`

## Issues

_後ほどまとめてCavalryのgitlabに上げたいものメモ_

* FPS inlet of Compositions do not react against external value node input.
* ~~Graph Editor pane is nice to have sliders that magnificy X-Y-axis indivisualy.~~
  * Resolved in RP15
* ~~Besier handle tweakability is better to be achieved through ease of magnification, rather than offset-ed drag area.~~
  * Resolved in RP15
* Symmetric parameters are nice to have "Symmetry" checkbox(e.g. Min/Max of Oscillator)
* Elements order in Scene Window is nice to be accessed by Key commands as well (in order to avoid getting unexpected nest/un-nest)
* Default Save Folder for Scenes could not be /Applications/Cavalry/Contents/Resources/