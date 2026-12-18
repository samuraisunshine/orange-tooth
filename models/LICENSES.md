# 3D-модели проекта «Железный заезд»

Все модели в `public/models/` — CC0 (общественное достояние), свободны для
коммерческого использования, без обязательной атрибуции. Исходные файлы
сохранены без изменений; в игре они клонируются, масштабируются под
физические габариты предметов и пикселизируются рендером в низком разрешении.

## Автомобили (`public/models/cars/`)

Источник: **Grab3D** (`https://grab3d.com`, лицензия CC0; прямая ссылка
`https://grab3d.com/dl/<slug>/<slug>.glb`). Модели реалистичных пропорций,
2K-текстуры, ≈ 15–20 тыс. треугольников.

| Файл | Тачка в игре (`id`) | Название в игре | Модель Grab3D |
| --- | --- | --- | --- |
| `1970s-sedan.glb` | `bucket` | Ржавая баржа | 1970s Sedan |
| `1980s-station-wagon.glb` | `hatch` | Универсал «Батя» | 1980s Station Wagon |
| `1970s-pickup-truck.glb` | `pickup` | Пикап «Молот» | 1970s Pickup Truck |
| `1970s-coupe.glb` | `muscle` | Купе «Козырь» | 1970s Coupe |
| `muscle-car.glb` | `ram` | V8 «Гром» | Muscle Car |
| `1980s-van.glb` | — (используется как «ржавая тачка» `hulk`) | — | 1980s Van |

Устройство: узлы `<slug>_body`, `<slug>_windows` и колёса
`<slug>_wheel_fl`, `_wheel_fr`, `_wheel_rl`, `_wheel_rr` (ось X, нос модели по +Z).
Краска запечена в текстуре `*_body_pbr` — при выборе краски она перекрашивается
в canvas (`getRecoloredTexture` в `src/assets.js`); материалы `*_paint*` без
текстуры получают цвет напрямую. Колёса синхронизируются с физикой в
`Run._syncCar`: мировой трансформ колеса из `getWheelTransform*` переводится
в локальное пространство родителя колеса.

## Хлам (`public/models/junk/`)

Источник: **Grab3D** (`https://grab3d.com`, лицензия CC0; прямая ссылка
`https://grab3d.com/dl/<slug>/<slug>.glb`) и один файл с `cdn.3dassets.dev`
(`https://cdn.3dassets.dev/assets/35213/v1/model.glb`).

| Файл | Тип в игре | Предмет | Источник |
| --- | --- | --- | --- |
| `traffic-cone.glb` | `cone` | Конус | Grab3D (`traffic-cone`) |
| `trash-can.glb` | `can` | Мусорный бак | Grab3D (`trash-can`) |
| `wooden-crate.glb` | `crate` | Деревянный ящик | Grab3D (`wooden-crate`) |
| `retro-tv.glb` | `tv` | Старый телевизор | Grab3D (`retro-tv`) |
| `oil-drum.glb` | `barrel` | Бочка | Grab3D (`oil-drum`) |
| `fridge.glb` | `fridge` | Холодильник | 3dassets.dev (asset 35213) |
| `washing-machine.glb` | `washing` | Стиральная машина | Grab3D (`washing-machine`) |
| `armchair.glb` | `armchair` | Кресло | Grab3D (`armchair`) |
| `vending-machine.glb` | `vending` | Торговый автомат | Grab3D (`vending-machine`) |
| `portable-toilet.glb` | `toilet` | Биотуалет | Grab3D (`portable-toilet`) |
| `upright-piano.glb` | `piano` | Пианино | Grab3D (`upright-piano`) |
| `trophy.glb` | `statue` | Трофей-кубок | Grab3D (`trophy`) |

Модели хлама имеют разные исходные размеры и число треугольников
(≈ 0,5–17,7 тыс.); при загрузке каждая копия вписывается в
физический бокс предмета (`ITEM_BY_TYPE[type].size`) и ставится низом на 0.
Если файл не загрузился, игра остаётся на процедурной модели-заглушке
(`src/models.js`).

`fridge.glb` содержит клипы анимации дверей — в игре они не проигрываются.
