<script>
    /**
     * Kalkulator wyceny usług malarskich.
     *
     * Na podstawie wymiarów pomieszczenia (wysokość, długość, szerokość)
     * wylicza powierzchnię ścian i sufitu, a następnie koszt robocizny,
     * farby (z uwzględnieniem liczby warstw) oraz kwotę netto / VAT / brutto.
     *
     * Komponent samodzielny (bez trasy) — do osadzenia na dowolnej stronie.
     */

    // --- Wymiary pomieszczenia (w metrach) ---
    let height = $state(2.6);
    let length = $state(4);
    let width = $state(3);

    // --- Robocizna ---
    let laborRate = $state(25); // zł za m²

    // --- Farba ---
    let coats = $state(2); // liczba warstw
    let paintEfficiency = $state(10); // wydajność farby: m² na 1 litr
    let paintPricePerLiter = $state(30); // zł za litr

    // --- Podatek ---
    let vatRate = $state(23); // %

    // Bezpieczne przekształcenie wartości pola na dodatnią liczbę.
    const num = (v) => {
        const n = Number(v);
        return Number.isFinite(n) && n > 0 ? n : 0;
    };

    // --- Powierzchnie ---
    // Ściany: obwód pomieszczenia × wysokość (pełne ściany, bez odejmowania otworów).
    const wallArea = $derived(2 * (num(length) + num(width)) * num(height));
    // Sufit: długość × szerokość.
    const ceilingArea = $derived(num(length) * num(width));
    const totalArea = $derived(wallArea + ceilingArea);

    // --- Farba ---
    // Litry potrzebne przy zadanej liczbie warstw i wydajności farby.
    const paintLiters = $derived(
        num(paintEfficiency) > 0 ? (totalArea * num(coats)) / num(paintEfficiency) : 0
    );
    // Litry do zakupu (farbę kupujemy w pełnych litrach — zaokrąglamy w górę).
    const paintLitersToBuy = $derived(Math.ceil(paintLiters));

    // --- Koszty ---
    const laborCost = $derived(totalArea * num(laborRate));
    const paintCost = $derived(paintLiters * num(paintPricePerLiter));
    const netto = $derived(laborCost + paintCost);
    const vatAmount = $derived((netto * num(vatRate)) / 100);
    const brutto = $derived(netto + vatAmount);

    const pln = (v) =>
        new Intl.NumberFormat('pl-PL', {
            style: 'currency',
            currency: 'PLN',
        }).format(v || 0);

    const m2 = (v) =>
        new Intl.NumberFormat('pl-PL', {
            minimumFractionDigits: 2,
            maximumFractionDigits: 2,
        }).format(v || 0);
</script>

<section
    class="mx-auto max-w-3xl rounded-2xl border border-gray-200 bg-white p-6 shadow-sm md:p-8"
    aria-labelledby="painting-calc-title"
>
    <header class="mb-6">
        <h2 id="painting-calc-title" class="text-2xl font-bold text-gray-900">
            Kalkulator wyceny malowania
        </h2>
        <p class="mt-1 text-sm text-gray-600">
            Podaj wymiary pomieszczenia i stawki, aby oszacować koszt usługi.
        </p>
    </header>

    <form class="space-y-8" onsubmit={(e) => e.preventDefault()}>
        <!-- Wymiary pomieszczenia -->
        <fieldset class="space-y-4">
            <legend class="text-lg font-semibold text-gray-900">Wymiary pomieszczenia</legend>
            <div class="grid grid-cols-1 gap-4 sm:grid-cols-3">
                <div>
                    <label for="calc-height" class="mb-1 block text-sm font-medium text-gray-700">
                        Wysokość (m)
                    </label>
                    <input
                        id="calc-height"
                        type="number"
                        min="0"
                        step="0.1"
                        inputmode="decimal"
                        bind:value={height}
                        class="w-full rounded-lg border border-gray-300 px-3 py-2.5 text-gray-900 focus-visible:border-medical-500 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-medical-500"
                    />
                </div>
                <div>
                    <label for="calc-length" class="mb-1 block text-sm font-medium text-gray-700">
                        Długość (m)
                    </label>
                    <input
                        id="calc-length"
                        type="number"
                        min="0"
                        step="0.1"
                        inputmode="decimal"
                        bind:value={length}
                        class="w-full rounded-lg border border-gray-300 px-3 py-2.5 text-gray-900 focus-visible:border-medical-500 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-medical-500"
                    />
                </div>
                <div>
                    <label for="calc-width" class="mb-1 block text-sm font-medium text-gray-700">
                        Szerokość (m)
                    </label>
                    <input
                        id="calc-width"
                        type="number"
                        min="0"
                        step="0.1"
                        inputmode="decimal"
                        bind:value={width}
                        class="w-full rounded-lg border border-gray-300 px-3 py-2.5 text-gray-900 focus-visible:border-medical-500 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-medical-500"
                    />
                </div>
            </div>
        </fieldset>

        <!-- Robocizna i farba -->
        <fieldset class="space-y-4">
            <legend class="text-lg font-semibold text-gray-900">Robocizna i farba</legend>
            <div class="grid grid-cols-1 gap-4 sm:grid-cols-2">
                <div>
                    <label for="calc-labor" class="mb-1 block text-sm font-medium text-gray-700">
                        Stawka robocizny (zł/m²)
                    </label>
                    <input
                        id="calc-labor"
                        type="number"
                        min="0"
                        step="0.5"
                        inputmode="decimal"
                        bind:value={laborRate}
                        class="w-full rounded-lg border border-gray-300 px-3 py-2.5 text-gray-900 focus-visible:border-medical-500 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-medical-500"
                    />
                </div>
                <div>
                    <label for="calc-coats" class="mb-1 block text-sm font-medium text-gray-700">
                        Liczba warstw
                    </label>
                    <input
                        id="calc-coats"
                        type="number"
                        min="1"
                        step="1"
                        inputmode="numeric"
                        bind:value={coats}
                        class="w-full rounded-lg border border-gray-300 px-3 py-2.5 text-gray-900 focus-visible:border-medical-500 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-medical-500"
                    />
                </div>
                <div>
                    <label for="calc-efficiency" class="mb-1 block text-sm font-medium text-gray-700">
                        Wydajność farby (m²/litr)
                    </label>
                    <input
                        id="calc-efficiency"
                        type="number"
                        min="0"
                        step="0.5"
                        inputmode="decimal"
                        bind:value={paintEfficiency}
                        class="w-full rounded-lg border border-gray-300 px-3 py-2.5 text-gray-900 focus-visible:border-medical-500 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-medical-500"
                    />
                </div>
                <div>
                    <label for="calc-paint-price" class="mb-1 block text-sm font-medium text-gray-700">
                        Cena farby (zł/litr)
                    </label>
                    <input
                        id="calc-paint-price"
                        type="number"
                        min="0"
                        step="0.5"
                        inputmode="decimal"
                        bind:value={paintPricePerLiter}
                        class="w-full rounded-lg border border-gray-300 px-3 py-2.5 text-gray-900 focus-visible:border-medical-500 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-medical-500"
                    />
                </div>
            </div>
        </fieldset>

        <!-- VAT -->
        <fieldset class="space-y-4">
            <legend class="text-lg font-semibold text-gray-900">Podatek</legend>
            <div class="max-w-xs">
                <label for="calc-vat" class="mb-1 block text-sm font-medium text-gray-700">
                    Stawka VAT (%)
                </label>
                <select
                    id="calc-vat"
                    bind:value={vatRate}
                    class="w-full rounded-lg border border-gray-300 px-3 py-2.5 text-gray-900 focus-visible:border-medical-500 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-medical-500"
                >
                    <option value={23}>23%</option>
                    <option value={8}>8%</option>
                    <option value={0}>0% (bez VAT)</option>
                </select>
            </div>
        </fieldset>
    </form>

    <!-- Wynik -->
    <div class="mt-8 rounded-xl bg-gray-50 p-6" aria-live="polite">
        <h3 class="mb-4 text-lg font-semibold text-gray-900">Podsumowanie wyceny</h3>

        <dl class="space-y-2 text-sm">
            <div class="flex justify-between">
                <dt class="text-gray-600">Powierzchnia ścian</dt>
                <dd class="font-medium text-gray-900">{m2(wallArea)} m²</dd>
            </div>
            <div class="flex justify-between">
                <dt class="text-gray-600">Powierzchnia sufitu</dt>
                <dd class="font-medium text-gray-900">{m2(ceilingArea)} m²</dd>
            </div>
            <div class="flex justify-between border-t border-gray-200 pt-2">
                <dt class="font-medium text-gray-700">Powierzchnia łączna</dt>
                <dd class="font-semibold text-gray-900">{m2(totalArea)} m²</dd>
            </div>

            <div class="flex justify-between pt-2">
                <dt class="text-gray-600">Zapotrzebowanie na farbę</dt>
                <dd class="font-medium text-gray-900">
                    {m2(paintLiters)} l (do zakupu: {paintLitersToBuy} l)
                </dd>
            </div>

            <div class="flex justify-between pt-2">
                <dt class="text-gray-600">Koszt robocizny</dt>
                <dd class="font-medium text-gray-900">{pln(laborCost)}</dd>
            </div>
            <div class="flex justify-between">
                <dt class="text-gray-600">Koszt farby</dt>
                <dd class="font-medium text-gray-900">{pln(paintCost)}</dd>
            </div>

            <div class="flex justify-between border-t border-gray-200 pt-2">
                <dt class="text-gray-700">Wartość netto</dt>
                <dd class="font-medium text-gray-900">{pln(netto)}</dd>
            </div>
            <div class="flex justify-between">
                <dt class="text-gray-600">VAT ({num(vatRate)}%)</dt>
                <dd class="font-medium text-gray-900">{pln(vatAmount)}</dd>
            </div>
        </dl>

        <div class="mt-4 flex items-center justify-between rounded-lg bg-medical-600 px-4 py-3">
            <span class="text-base font-semibold text-white">Razem brutto</span>
            <span class="text-xl font-bold text-white">{pln(brutto)}</span>
        </div>
    </div>
</section>
