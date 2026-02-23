# 🎨 Git-Emoji Guide — Emojis for Better Git Commit Messages

> **Créditos / Credits:** Esta guía está basada íntegramente en el trabajo original de **[Babak K. Shandiz](https://github.com/babakks)**.  
> Fuente original: [Git-Emoji: Emojis for Better Git Commit Messages](https://babakks.github.io/article/2020/07/01/git-emoji.html) — publicado el 3 de julio de 2020.  
> Dataset oficial: [@git-emoji/dataset-js](https://www.npmjs.com/package/@git-emoji/dataset-js) · Extensión VS Code: [Git-Emoji](https://marketplace.visualstudio.com/items?itemName=babakks.vscode-git-emoji)  
>
> *Este repositorio es una recopilación de referencia personal con fines educativos. Todo el mérito intelectual pertenece al autor original.*

---

## 📖 ¿Qué es Git-Emoji?

Git-Emoji es un proyecto creado por Babak K. Shandiz para promover el uso de emojis en los mensajes de commit de Git. La idea es aprovechar la tersidad y excelente legibilidad de los emojis para hacer el historial de commits más claro y expresivo.

Si usas **VS Code**, puedes instalar la extensión oficial [Git-Emoji](https://marketplace.visualstudio.com/items?itemName=babakks.vscode-git-emoji) para recibir sugerencias contextuales directamente en tu editor.

---

## 🗂️ Tabla de Emojis por Contexto (ContextV2 Dataset)

Encuentra el emoji ideal buscando el verbo, sustantivo o adjetivo que describe tu commit.

| Emojis | Contexto (verbo / sustantivo / adjetivo) |
|--------|------------------------------------------|
| 🐞 `:beetle:`<br>🐛 `:bug:` | bogus · bug · bugfix |
| 🔨 `:hammer:`<br>⚒ `:hammer_and_pick:`<br>🛠 `:hammer_and_wrench:`<br>🔧 `:wrench:` | amend · construct · correct · establish · fix · implement · patch · re-establish · re-factor · re-implement · re-stablish · reestablish · refactor · reimplement · repair · restablish · rewrite · rewriting |
| ⛔️ `:no_entry:`<br>🚫 `:no_entry_sign:` | erroneous · faulty · foul · incorrect · wrong |
| 🗃 `:card_file_box:`<br>📦 `:package:` | archive · archiving · box · contain · container · dependencies · dependency · dependent · library · package · packaging |
| 🗳 `:ballot_box:`<br>🗃 `:card_file_box:`<br>🎁 `:gift:`<br>📥 `:inbox_tray:`<br>👐 `:open_hands:`<br>📤 `:outbox_tray:`<br>📦 `:package:`<br>🐚 `:shell:` | cover · held · hold · safe · shell · wrap |
| 📎 `:paperclip:`<br>🖇 `:paperclips:` | attach |
| 👥 `:busts_in_silhouette:`<br>🎭 `:performing_arts:` | combination · combine · combining · convolve · convolving · distill · merge · merging · mix |
| 🥂 `:clinking_glasses:`<br>🤝 `:handshake:` | handshake · handshaking · intro · introduce · introducing · introduction · unification · unify · unite · uniting |
| ➕ `:heavy_plus_sign:`<br>🪡 `:sewing_needle:` | add · append · insert · postfix · prefix · prepend · suffix |
| 💣 `:bomb:`<br>🔥 `:fire:`<br>🗑 `:wastebasket:` | delete · deleting · deletion · drop · removal · remove · removing · trash |
| 🗄 `:file_cabinet:` | archive · archiving · seal |
| ✖️ `:heavy_multiplication_x:`<br>❎ `:negative_squared_cross_mark:`<br>❌ `:x:` | cancel · close · closing · disable · disabling |
| ✋ `:hand:`<br>🛑 `:stop_sign:` | deprecate · deprecating · deprecation |
| 📤 `:outbox_tray:`<br>✂️ `:scissors:` | away · exclude · excluding · exclusion |
| 🔢 `:1234:`<br>📶 `:signal_strength:` | arrange · arranging · order · re-arrange · re-arranging · rearrange · rearranging · reorder · sort |
| 📜 `:scroll:` | array · list · queue · queueing · stack |
| 🎨 `:art:`<br>💄 `:lipstick:`<br>💅 `:nail_care:` | beautification · beautiful · beautify · beauty · cosmetics · embellish · format · pretties · prettification · prettify · pretty |
| ✨ `:sparkles:` | enhance · enhancing · improve · improving · polish |
| ⏫ `:arrow_double_up:` | update · updating · upgrade · upgrading |
| ⏬ `:arrow_double_down:` | degradation · degrade · degrading · downgradation · downgrade · downgrading |
| 🔃 `:arrows_clockwise:`<br>🔄 `:arrows_counterclockwise:` | refresh |
| 👓 `:eyeglasses:` | readability · readable |
| 📝 `:pencil:` | register |
| ☑️ `:ballot_box_with_check:`<br>✔️ `:heavy_check_mark:`<br>✅ `:white_check_mark:` | confirm · conform · validate · validating · validation · validator · verification · verifier · verifies · verify |
| 🔨 `:hammer:`<br>🖊 `:pen:`<br>💉 `:syringe:`<br>🔧 `:wrench:` | applied · apply · commit · put · set |
| 👶 `:baby:`<br>🐤 `:baby_chick:` | immature · initial · pre-mature · premature |
| 🎁 `:gift:`<br>🆕 `:new:`<br>🌱 `:seedling:` | feature · featuring · fresh · new |
| ⬆️ `:arrow_up:`<br>➕ `:heavy_plus_sign:` | bump · increase · increasing · increment · up |
| ⬇️ `:arrow_down:`<br>➖ `:heavy_minus_sign:` | decrease · decreasing · decrement · down |
| 🏷 `:label:` | revision · version |
| ↔️ `:left_right_arrow:`<br>🎭 `:performing_arts:` | alternate · alternating · alternation · alternative · switch |
| 💡 `:bulb:`<br>🌞 `:sun_with_face:` | awake · awaking · awoke · day · daylight · enable · enabling · light · on · wake · waking · woke |
| 🌙 `:crescent_moon:`<br>💤 `:zzz:` | dark · disable · disabling · night · off · sleep |
| 👕 `:shirt:` / `:tshirt:` | lint · style · styling |
| 🚿 `:shower:` | clean |
| ♻️ `:recycle:` | recycle · recycling |
| 🕵 `:detective:`<br>🔍 `:mag:`<br>🔎 `:mag_right:` | assess · rethink · retro · retrospect |
| 🗜 `:clamp:` | fixture · fixturing |
| ⚗️ `:alembic:` | test |
| 🔍 `:mag:`<br>🔎 `:mag_right:`<br>🔬 `:microscope:` | browse · browsing · check · exam · find · found · look up · lookup · query · review · search · select · supervise · supervising · supervision |
| 📏 `:ruler:`<br>📐 `:triangular_ruler:` | align · measure · measuring · meter · metre · transform |
| ✈️ `:airplane:`<br>🚁 `:helicopter:`<br>🛩 `:small_airplane:` | move · moving · send · sent · transport |
| 🚀 `:rocket:` | deploy · install · launch · publish · set-up · setup |
| 📻 `:radio:`<br>📡 `:satellite:`<br>📺 `:tv:` | broadcast · produce · producing · production |
| ✉️ `:envelope:` | email · mail |
| ❔ `:grey_question:`<br>❓ `:question:` | ask · inquiry · query · question · request |
| 📥 `:inbox_tray:` | fetch · inbound · receive · receiving · take · taking · took |
| 👂 `:ear:` | callback · call-back · consume · consuming · consumption · listen · subscribe · subscribing |
| ⏳ `:hourglass_flowing_sand:`<br>⏸ `:pause_button:` | await · stand-by · standby |
| ⏰ `:alarm_clock:`<br>⏱ `:stopwatch:`<br>⏲ `:timer:` | cron · job · time · timing |
| 📆 `:calendar:`<br>🗓 `:spiral_calendar:` | calendar · date · period · repeat · repetition · repetitive · schedule · scheduling |
| ↩️ `:leftwards_arrow_with_hook:` | reset · revert · roll back · rollback · undo |
| ↪️ `:arrow_right_hook:` | redo |
| 📘 `:blue_book:`<br>📚 `:books:`<br>📙 `:orange_book:` | book · doc · document · guide · guiding · manual · readme · reference · referencing |
| 📝 `:pencil:`<br>✍️ `:writing_hand:` | comment · draft · notation · note · noting · text |
| 📜 `:scroll:` | log · record |
| ❗️ `:exclamation:`<br>❕ `:grey_exclamation:`<br>⚠️ `:warning:` | beware · bewaring · caution · look out · lookout · notice · noticing · warn · warning |
| ✋ `:hand:` | avoid · prevent · safe |
| 💀 `:skull:`<br>🛑 `:stop_sign:` | abort · crash · deadlock · dead-lock · error · exception · hang · kill · stop |
| ☣️ `:biohazard:`<br>☠️ `:skull_and_crossbones:` | danger · hazard |
| 👨 `:man:`<br>👩 `:woman:` | human · operator · user |
| 👦 `:boy:`<br>👨 `:man:`<br>👴 `:older_man:` | boy · male · man |
| 👧 `:girl:`<br>👵 `:older_woman:`<br>👩 `:woman:` | female · girl · woman |
| 🖼 `:framed_picture:` | canvas · css · front-end · frontend · html · image · imaging · picture · ui · user experience · user interface · ux · view |
| ⚙️ `:gear:` | config · option · parameter · set-up · setting · setup |
| 🤡 `:clown:`<br>🎭 `:performing_arts:` | emulate · emulating · emulation · fake · faking · impersonate · impersonation · improvise · improvising · mock · simulate · simulating · simulation · stub |
| 🕵 `:detective:` | inspect · investigate · investigating · investigation · investigator · spies · spy |
| 🔑 `:key:`<br>🗝 `:old_key:` | field · key · properties · property |
| 🏃 `:runner:` | action · execute · executing · execution · play · ran · run · start |
| 🤸‍♂ `:man_cartwheeling:`<br>🤸‍♀ `:woman_cartwheeling:` | behavior · behaviour · function · method |
| ✋ `:hand:`<br>❗️ `:heavy_exclamation_mark:` | bound · boundaries · boundary · ceiling · constrain · floor · limit · restrain · restrict · threshold |
| 🗒 `:spiral_notepad:` | body · content · detail |
| 📚 `:books:` | info · information |
| 💻 `:computer:` | data |
| 💾 `:floppy_disk:` | buffer · memorize · memory · persist · save · saving · serialization · serialize · storage · store · storing · write · writing |
| 📤 `:outbox_tray:` | deserialization · deserialize · deserializing · load · read |
| 🔐 `:closed_lock_with_key:`<br>🛡 `:shield:` | acl · antivirus · conceal · encode · encoding · encrypt · guard · hash · hidden · hide · hiding · lock · protect · restrict · scramble · secret · secure · securing · security · shield · sign |
| 👮 `:policeman:`<br>👮‍♀ `:policewoman:` | authenticate · authenticating · authentication · authorization · authorize · authorizing |
| 📂 `:open_file_folder:` | open |
| 🔓 `:unlock:` | decode · decoding · decrypt · release · releasing · reveal · uncover · unleash · unscramble · unveil |
| 🔑 `:key:` | access |
| 🌍 `:earth_africa:`<br>🗺 `:world_map:` | address · identifier · location · path · route · routing · uri · url |
| 🎨 `:art:`<br>🖼 `:framed_picture:` | demonstrate · demonstrating · demonstration · draw · drew · illustrate · illustrating · illustration · paint |
| 📽 `:film_projector:`<br>📺 `:tv:` | display · show · visibility · visible |
| 🖨 `:printer:` | print |
| ✂️ `:scissors:` | ignore · ignoring · jump · skip · unfollow |
| 🗑 `:wastebasket:` | forget · forgot · neglect · overlook |
| 🔃 `:arrows_clockwise:`<br>🔄 `:arrows_counterclockwise:` | re-attempt · re-boot · re-run · re-start · reattempt · reboot · reconnect · reconstruct · repeat · rerun · restart · retried · retry |
| ⏯ `:play_or_pause_button:` | attempt · began · begin · begun · boot · init · initialization · initialize · initializing · launch · ran · run · start · trial · tried · try |
| ⏸ `:pause_button:` | held · hold · hold-up · holdup · interrupt · pause · pausing · suspend · suspension · wait |
| ✋ `:hand:`<br>⏹ `:stop_button:` | abort · end · kill · stop |
| 💣 `:bomb:` | destroy · destruct · destruction · dispose · disposing · disposition |
| 🎧 `:headphone:` | silence · silencing · silent · suppress |
| 🚩 `:triangular_flag_on_post:` | direct · guide · guiding · instruct · landmark · navigate · navigating · navigation · navigator · redirect |
| 🏠 `:house:` | base · home · origin · root |
| 🧠 `:brain:` | brain · center · centre · core |
| ❤️ `:heart:` | heart · middle · middling |
| ☣️ `:biohazard:`<br>☠️ `:skull_and_crossbones:` | breach · compromise · compromising · hack · hole · penetrate · penetrating · penetration · trespass · vulnerabilities · vulnerability |
| 🧩 `:jigsaw:` | add-in · addin · component · modular · modulation · module · plug-in · plugin |
| 💿 `:cd:` | disc · image · imaging |
| 🤹‍♂ `:man_juggling:`<br>🤹‍♀ `:woman_juggling:` | dealer · intermediate · intermediating · intermediation · middleman · middleware · middle-ware |
| 🕸 `:spider_web:` | graph · net · network · radial |
| 🌳 `:tree:` | tree |
| 🍃 `:leaf:` | edge · leaf · leaves |
| 🏗 `:building_construction:` | construct · structural · structure · structuring |
| 🗺 `:world_map:` | area · range · ranging |
| ☔️ `:umbrella:` | cover · shadow · support |
| 🔁 `:repeat:` | enumerate · enumerating · enumeration · for · iterate · iterating · iteration · loop · loopback · repeat · repetition · repetitive · while · whilst |
| 🚧 `:construction:`<br>⏳ `:hourglass_flowing_sand:` | block · hinder · pend · wip · work in progress · work-in-progress |

---

## 🛠️ Recursos Oficiales

| Recurso | Enlace |
|---------|--------|
| 📝 Blog post original | [babakks.github.io](https://babakks.github.io/article/2020/07/01/git-emoji.html) |
| 📦 NPM Package | [@git-emoji/dataset-js](https://www.npmjs.com/package/@git-emoji/dataset-js) |
| 💻 GitHub Dataset | [git-emoji/dataset-js](https://github.com/git-emoji/dataset-js) |
| 🔌 VS Code Extension | [Git-Emoji en Marketplace](https://marketplace.visualstudio.com/items?itemName=babakks.vscode-git-emoji) |
| 👤 Autor en GitHub | [@babakks](https://github.com/babakks) |

---

## 📄 Licencia y Créditos

Todo el contenido, dataset y concepto de Git-Emoji es obra de **Babak K. Shandiz** ([@babakks](https://github.com/babakks)).  
Este repositorio es una referencia personal/educativa sin fines comerciales.  
Si este material te fue útil, visita y apoya el proyecto original. ⭐
