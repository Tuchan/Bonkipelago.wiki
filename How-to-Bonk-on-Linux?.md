> [!NOTE]
> This guide assumes you can already launch vanilla Megabonk on Linux.

Since you’re running the Windows version of Megabonk through Wine, Proton, or CrossOver, follow your mod loader’s Windows installation instructions. Then set the DLL override for your loader. In Steam, right-click Megabonk, open **Properties > General > Launch Options**, and paste the Steam launch option.
<br>If you want to use a global environmental variable, then change it at your own discretion.

| Mod loader | Environmental Variable | Steam launch option |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Tuchan/Bonkipelago/main/assets/melonloader.svg" alt="" width="18" height="18" align="absmiddle"> MelonLoader | `WINEDLLOVERRIDES="version=n,b"` | `WINEDLLOVERRIDES="version=n,b" %command%` |
| <img src="https://raw.githubusercontent.com/Tuchan/Bonkipelago/main/assets/bepinex.png" alt="" width="25" height="18" align="absmiddle"> BepInEx | `WINEDLLOVERRIDES="winhttp=n,b"` | `WINEDLLOVERRIDES="winhttp=n,b" %command%` |