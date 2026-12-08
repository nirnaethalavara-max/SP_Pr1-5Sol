# SP_Pr1-5 — Дыялогавыя вокны і рэсурсы ў Win32 API

*[Беларуская](#беларуская) | [English](#english)*

---

## Беларуская

Навучальны дэсктопны праект на мове **C++** з выкарыстаннем **Win32 API** (Visual Studio), прысвечаны стварэнню і апрацоўцы мадальных дыялогавых вокнаў і элементаў кіравання праз рэсурсы прыкладання (`.rc`).

### Функцыянал праграмы
Прыкладанне змяшчае галоўнае меню (`File` / `Help`), з якога выклікаюцца тры карыстальніцкія дыялогавыя вокны (праз функцыю `DialogBox`) і стандартнае акно «Аб праграме»:

* **`MyDlg` (`IDD_DIALOG1`)** — інфармацыйнае дыялогавае акно з адлюстраваннем бягучага сістэмнага часу (`GetLocalTime`), якое абнаўляецца пры ініцыялізацыі акна (`WM_INITDIALOG`).
* **`DCtl` (`IDD_DIALOG2`)** — дыялогавае акно з наборам элементаў кіравання: тэкставым полем (`Edit`), спісам (`ListBox`) і кнопкамі дзеянняў («Сохранить», «Добавить»).
* **`DTxt` (`IDD_DIALOG3`)** — дыялогавае акно для працы з тэкстам, якое змяшчае шматрадковае/вялікае поле ўводу (`Edit`) і кнопку загрузкі дадзеных («Загрузить»).
* **`About` (`IDD_ABOUTBOX`)** — стандартнае дыялогавае акно са звесткамі аб версіі праграмы.

### Структура праекта
* **`SP_Pr1-5.cpp`** — галоўны модуль: рэгістрацыя класа акна, цыкл апрацоўкі паведамленняў, аконная працэдура `WndProc` і працэдуры дыялогавых вокнаў (`MyDlgProc`, `DlgCtlProc`, `DlgTxtProc`, `About`).
* **`SP_Pr1-5.rc` / `Resource.h`** — скрыпт рэсурсаў і загаловачны файл ідэнтыфікатараў (шаблоны дыялогаў, меню, гарачыя клавішы, іконкі).
* **`SP_Pr1-5.h` / `framework.h`** — загаловачныя файлы праекта.

### Тэхналогіі і патрабаванні
* **Мова:** C++
* **API:** Windows API (Win32, Dialogs, Resources)
* **Асяроддзе распрацоўкі:** Microsoft Visual Studio (Toolset `v143`, Windows SDK 10.0)
* **Платформы зборкі:** `x64`, `Win32` (`Debug` / `Release`)

### Зборка і запуск
1. Клануйце рэпазіторый або спампуйце архіў з кодам.
2. Адкрыйце файл рашэння (`.sln`) або файл праекта `SP_Pr1-5.vcxproj` у **Visual Studio**.
3. Абярыце патрэбную канфігурацыю (`Debug` / `Release`) і платформу (`x64` / `Win32`).
4. Націсніце `Ctrl + F5` для зборкі і запуску прыкладання.

---

## English

An educational **C++** desktop project built with the **Win32 API** in Visual Studio, demonstrating the creation and event handling of modal dialog boxes and UI controls using application resources (`.rc`).

### Features
The application features a main menu (`File` / `Help`) that launches three custom modal dialog boxes (via `DialogBox`) along with a standard "About" dialog:

* **`MyDlg` (`IDD_DIALOG1`)** — an informational dialog displaying the current local system time (`GetLocalTime`) initialized on `WM_INITDIALOG`.
* **`DCtl` (`IDD_DIALOG2`)** — a dialog demonstrating standard child controls: an input field (`Edit`), a `ListBox`, and action buttons ("Save", "Add").
* **`DTxt` (`IDD_DIALOG3`)** — a text-handling dialog containing a large `Edit` control and a "Load" button.
* **`About` (`IDD_ABOUTBOX`)** — a standard modal dialog displaying application version information.

### Project Structure
* **`SP_Pr1-5.cpp`** — Main source file implementing window class registration, the message loop, `WndProc`, and dialog procedures (`MyDlgProc`, `DlgCtlProc`, `DlgTxtProc`, `About`).
* **`SP_Pr1-5.rc` / `Resource.h`** — Resource script and resource ID definitions (dialog templates, menus, accelerators, icons).
* **`SP_Pr1-5.h` / `framework.h`** — Project header files.

### Tech Stack & Requirements
* **Language:** C++
* **API:** Windows API (Win32, Dialogs, Resources)
* **IDE:** Microsoft Visual Studio (Toolset `v143`, Windows SDK 10.0)
* **Build Platforms:** `x64`, `Win32` (`Debug` / `Release`)

### Build & Run
1. Clone the repository or download the source archive.
2. Open the solution file (`.sln`) or `SP_Pr1-5.vcxproj` in **Visual Studio**.
3. Select the target configuration (`Debug` / `Release`) and platform (`x64` / `Win32`).
4. Press `Ctrl + F5` to build and run the application.
