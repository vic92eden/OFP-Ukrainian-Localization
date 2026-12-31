# Operation Flashpoint: Resistance 1.96 українською

Мод перекладає українською меню, елементи інтерфейсу та ігрові повідомлення. Він встановлюється в окрему папку й не замінює оригінальні файли гри.

Для запуску потрібна встановлена **Operation Flashpoint: Resistance 1.96** для Windows. Українське озвучення та переклади місій і кампаній до цієї версії не входять.

![Головне меню Operation Flashpoint українською](screenshots/menu.webp)

## Встановлення

1. На сторінці проєкту в GitHub натисніть **Code → Download ZIP** і розпакуйте архів.
2. Відкрийте папку гри, у якій лежить `FLASHPOINTRESISTANCE.EXE`.
3. З розпакованого архіву скопіюйте туди **папку `ukrainian_language` цілком**. Залиште її назву без змін.

Наприклад, якщо гра встановлена в `D:\Games\OFP`, файли мають мати такі шляхи.

```text
D:\Games\OFP\FLASHPOINTRESISTANCE.EXE
D:\Games\OFP\ukrainian_language\START.exe
D:\Games\OFP\ukrainian_language\manifest.cfg
```

## Запуск

Відкрийте папку `ukrainian_language` і двічі клацніть **`START.exe`**. Для швидкого запуску створіть ярлик на робочому столі. Сам файл залиште поруч із `manifest.cfg`.

Щоб грати без перекладу, запустіть гру звичайним способом без параметра `-mod=ukrainian_language`.

### Запуск без START.exe

Відкрийте PowerShell у папці з `FLASHPOINTRESISTANCE.EXE` і виконайте наведену нижче команду.

```powershell
.\FLASHPOINTRESISTANCE.EXE -nosplash -nomap -mod=ukrainian_language
```

## Скриншоти з гри

| Спорядження та карта | Накази загону |
| :---: | :---: |
| [![Спорядження бійця на тлі карти](screenshots/gear.webp)](screenshots/gear.webp) | [![Меню наказів загону](screenshots/orders.webp)](screenshots/orders.webp) |
| **Дії біля автомобіля** | **Екран після загибелі** |
| [![Вибір місця в автомобілі](screenshots/actions.webp)](screenshots/actions.webp) | [![Переклад цитати й кнопок після загибелі](screenshots/retry.webp)](screenshots/retry.webp) |

## Якщо гра не запускається

- **Не знайдено файл гри.** Перевірте, чи папка `ukrainian_language` лежить безпосередньо поруч із `FLASHPOINTRESISTANCE.EXE`. Після розпакування ZIP іноді залишається зайва вкладена папка.
- **Не знайдено manifest.cfg.** Перевірте, чи він лежить поруч із `START.exe`. У повідомленні про помилку може з’явитися стара назва запускача `UAInf.exe`.

## Видалення

Закрийте гру й видаліть папку `ukrainian_language` та ярлик, якщо створювали його.

## Знайшли помилку в перекладі?

У розділі [Issues](https://github.com/vic92eden/OFP-Ukrainian-Localization/issues) вкажіть, де з’являється напис, наведіть його текст і запропонуйте виправлення. За можливості додайте знімок екрана.

---

## ☕ Підтримати автора

Якщо вам сподобалася українська локалізація, ви можете
добровільно підтримати автора та його подальші проєкти.

[![Donatello](https://img.shields.io/badge/Donatello-Підтримати_автора-3867ED?style=for-the-badge)](https://donatello.to/vic92eden)

Усі матеріали локалізації залишаються безкоштовними.
Фінансова підтримка є виключно добровільною та не надає
жодних додаткових переваг чи ексклюзивного контенту.

Дякую за підтримку! 💙💛

**Автор локалізації:** [vic92eden](https://github.com/vic92eden)
