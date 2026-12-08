# Corpus Runway

A browser-based retirement corpus planner that estimates how much money you need at the beginning of your withdrawal period to fund expenses, loan payments, recurring yearly costs, and one-time spends through your chosen final year.

Corpus Runway is a standalone HTML application. It runs in the browser and does not require a server, account, or cloud database.

## Features

- **Retirement corpus estimate** – calculate the starting corpus required for a selected withdrawal period.
- **Monthly expenses and assumptions** – enter current monthly expenses, annual inflation, expected annual return, and the first and last withdrawal years.
- **Optional safety buffer** – add a percentage cushion to the calculated corpus requirement.
- **Loan EMI planning** – include a monthly EMI and the final year in which it is payable.
- **Additional income streams** – model recurring monthly income, such as rent or pension, with start and end years and annual income growth. Income offsets withdrawals from the corpus.
- **Yearly spends** – include recurring annual expenses such as school fees or holidays.
- **Named one-time spends** – record an individual name, year, and amount for large planned costs such as a renovation or wedding.
- **Scenario management** – create, switch between, rename, duplicate, and delete retirement scenarios.
- **Scenario comparison** – compare saved scenarios by retirement period, safety buffer, and estimated corpus target.
- **Year-by-year visualisation** – view the corpus requirement or spending over time, with a detailed yearly schedule.
- **Today's rupees** – optionally view projected future values adjusted for inflation.
- **Sensitivity analysis** – compare the required corpus under nearby return and inflation assumptions.
- **PDF report** – use the Export PDF button to print the report or save it as a PDF through the browser's print dialog.
- **JSON backup and restore** – export all saved scenarios to a JSON file and import them later.

## Run locally

No build step or package installation is required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Enter the required assumptions and add any optional expenses, income, or loan details.

For the most consistent browser-storage behaviour, you can also serve the folder through a simple local web server rather than opening the file directly. For example, if Python is installed:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Deploy with GitHub Pages

1. Push `index.html` and this `README.md` to the root of a GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the `main` branch and the `/ (root)` folder, then save.
5. Once deployment completes, open the GitHub Pages URL shown on that settings page. It will usually look like `https://<username>.github.io/<repository>/`.

Every time you commit and push an updated `index.html` to the selected branch, GitHub Pages will publish the change.

## Local data and privacy

- Scenarios are stored in the browser's **IndexedDB** database on the current device. Changes are saved automatically as you work.
- No account or sign-in is needed. The app does not send scenario data to a cloud service or application backend.
- Data is specific to the browser profile and device. It does **not** automatically sync between a laptop, phone, or different browsers.
- Clearing site data/browser storage, using private browsing, browser storage eviction, or losing the device may remove locally stored scenarios.
- Use **Export backup** regularly and keep the downloaded JSON file somewhere safe. Use **Import backup** to restore scenarios or move them to another device/browser.
- Importing a backup keeps existing scenarios and adds the imported scenarios; it does not replace the current set.
- The app can migrate an older single-plan save from the browser's `localStorage` key `corpus-runway-v2` into its IndexedDB scenario store when no scenarios exist yet. The legacy value is not deleted by this migration.

## Calculation assumptions

The calculator is a planning model, not a forecast or a guarantee of investment performance.

- The required starting corpus is calculated by working backwards through the monthly cash flows over the selected withdrawal period.
- In each month, the corpus first earns the assumed monthly return. Monthly living expenses and any applicable EMI are then paid, and active additional income offsets the withdrawal.
- Annual rates can be converted to monthly rates using either **annual rate ÷ 12** or the **effective monthly rate** `(1 + annual rate)^(1/12) − 1`.
- The optional setting to inflate monthly expenses to the first withdrawal year applies inflation between the current calendar year and the first withdrawal year.
- Yearly spends and one-time spends are paid in December. Their entered amounts are not inflated by the calculator.
- Additional income is assumed to be received monthly. Its amount grows at the entered annual growth rate from its start year. Income is not tax-adjusted.
- The safety buffer is added on top of the calculated starting corpus requirement.
- The **Today's rupees** view expresses future amounts in current purchasing-power terms using the entered inflation assumption.
- Taxes, fees, changing asset allocation, irregular investment returns, healthcare shocks, and other personal circumstances are not modelled unless represented through the inputs.

Review the assumptions carefully and consider testing conservative return and higher inflation scenarios before relying on the result. This tool is for educational planning and is not financial, tax, or investment advice.

## Browser support

Use a modern browser with JavaScript and IndexedDB enabled. If browser storage is unavailable or disabled, local scenario saving may not work. The calculator itself requires no external JavaScript packages or build tools.

## Repository contents

```text
.
├── index.html   # Complete standalone application
└── README.md    # Project documentation
```
