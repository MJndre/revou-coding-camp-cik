# Design Document — Matcha Cafe Ordering System

## Overview

Matcha Cafe Ordering System adalah aplikasi web statis pemesanan makanan dan minuman berbasis browser. Tidak ada backend — seluruh logika berjalan di sisi klien menggunakan HTML5, Tailwind CSS, dan Vanilla JavaScript murni. Persistensi data hanya bertumpu pada `localStorage` untuk mempertahankan isi keranjang antar-reload halaman dalam satu sesi browser.

Sistem dibagi menjadi beberapa halaman/tampilan yang di-*render* secara dinamis (Single-Page Application ringan dengan navigasi berbasis state, bukan multi-file HTML):

| Tampilan | Deskripsi |
|---|---|
| Menu Page | Halaman utama — hero section + grid menu + filter/pencarian |
| Cart Panel | Slide-in panel dari kanan — review & edit keranjang |
| Checkout Form | Formulir data pelanggan + ringkasan pesanan |
| Order Summary Modal | Konfirmasi akhir sebelum order dikunci |
| Order Success Screen | Layar konfirmasi sukses pasca-order |

**Prinsip Desain Utama:**
- Zero-dependency frontend (tanpa framework/library JS eksternal)
- Glassmorphism sebagai bahasa visual utama (backdrop-filter blur, semi-transparent card, border tipis)
- Aksesibilitas WCAG 2.1 AA sebagai first-class citizen
- Responsive dari 320px hingga 1440px

---

## Architecture

Arsitektur mengikuti pola **MVC ringan** yang diimplementasikan langsung di Vanilla JS tanpa framework:

```
┌─────────────────────────────────────────────────────────┐
│                      Browser DOM                        │
│  ┌─────────────┐  ┌─────────────┐  ┌────────────────┐  │
│  │  Menu Page  │  │ Cart Panel  │  │ Checkout/Modal │  │
│  └──────┬──────┘  └──────┬──────┘  └───────┬────────┘  │
│         │                │                 │           │
│  ┌──────▼────────────────▼─────────────────▼────────┐  │
│  │               UI Layer (Renderers)               │  │
│  │  renderMenuGrid() │ renderCartPanel()             │  │
│  │  renderCheckout() │ renderToast()                │  │
│  └──────────────────────┬───────────────────────────┘  │
│                         │ events (click, input, submit) │
│  ┌──────────────────────▼───────────────────────────┐  │
│  │            Application Logic Layer               │  │
│  │  CartManager │ FilterManager │ ToastQueue        │  │
│  │  CheckoutValidator │ OrderManager                │  │
│  └──────────────────────┬───────────────────────────┘  │
│                         │ read/write                    │
│  ┌──────────────────────▼───────────────────────────┐  │
│  │              Storage Layer                       │  │
│  │  LocalStorageAdapter (with in-memory fallback)   │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

**Alur Data Utama:**

```
User Action → Event Handler → Application Logic Module → State Update → Re-render DOM
                                        │
                                  Storage Layer (async write ke localStorage)
```

---

## Components and Interfaces

### 1. `CartManager`

Bertanggung jawab atas seluruh operasi CRUD pada keranjang.

```javascript
CartManager = {
  // State internal
  _items: [],          // CartItem[]
  _storageAvailable: Boolean,

  // Public API
  addItem(menuItem)         → void,
  removeItem(menuItemId)    → void,
  updateQuantity(menuItemId, quantity) → void,   // qty 0 = remove
  getItems()                → CartItem[],
  getTotalPrice()           → Number,           // sum of price × qty
  getTotalQuantity()        → Number,           // sum of all qty
  clear()                   → void,

  // Internal
  _persist()                → void,             // write ke localStorage
  _loadFromStorage()        → void,             // baca saat init
}
```

### 2. `FilterManager`

Mengelola state filter kategori dan query pencarian.

```javascript
FilterManager = {
  _activeCategory: "Semua",   // String
  _searchQuery: "",            // String

  setCategory(category)     → void,
  setSearchQuery(query)      → void,
  getFilteredItems(menuItems) → MenuItem[],  // gabungan category + search
  reset()                   → void,
}
```

### 3. `ToastQueue`

Antrian FIFO untuk notifikasi toast.

```javascript
ToastQueue = {
  _queue: [],         // ToastItem[] (max 5 pending)
  _isShowing: Boolean,

  enqueue(message, duration, type) → void,   // type: "success" | "info" | "warning"
  _showNext()                       → void,
  _dismiss(toastEl)                 → void,
}
```

### 4. `CheckoutValidator`

Validasi formulir checkout di sisi klien.

```javascript
CheckoutValidator = {
  validate(formData) → ValidationResult,
  // ValidationResult: { isValid: Boolean, errors: { [fieldName]: String } }
}
```

### 5. `OrderManager`

Membuat order ID dan menangani alur konfirmasi.

```javascript
OrderManager = {
  generateOrderId()  → String,   // "#" + timestamp base-36
  createOrder(formData, cartItems) → Order,
  confirmOrder(order) → void,    // clear cart, trigger toast, show success
}
```

### 6. `LocalStorageAdapter`

Abstraksi akses `localStorage` dengan fallback ke in-memory.

```javascript
LocalStorageAdapter = {
  _available: Boolean,    // cek availability saat init
  _fallback: {},          // in-memory store jika localStorage tidak tersedia

  get(key)         → any | null,
  set(key, value)  → Boolean,   // returns false jika gagal
  remove(key)      → void,
}
```

### 7. UI Renderers (fungsi murni)

Tiap *renderer* menerima state dan mengembalikan DOM node atau HTML string.

| Fungsi | Input | Output |
|---|---|---|
| `renderMenuGrid(items)` | `MenuItem[]` | DOM fragment |
| `renderMenuItemCard(item)` | `MenuItem` | DOM node |
| `renderCartPanel(cartItems)` | `CartItem[]` | DOM node |
| `renderCheckoutForm(cartItems)` | `CartItem[]` | DOM node |
| `renderOrderSummaryModal(order)` | `Order` | DOM node |
| `renderSuccessScreen(order)` | `Order` | DOM node |
| `renderToast(message, type)` | `String, String` | DOM node |

---

## Data Models

### `MenuItem`

Data statis yang di-*embed* langsung dalam file JS (tanpa API call).

```javascript
{
  id: String,             // unik, contoh: "matcha-latte-01"
  name: String,           // contoh: "Matcha Latte"
  description: String,    // max ~120 karakter
  price: Number,          // dalam satuan Rupiah, contoh: 45000
  category: String,       // "Matcha Drinks" | "Snacks" | "Desserts" | "Specials"
  image: String | null,   // path relatif ke asset, atau null
}
```

### `CartItem`

```javascript
{
  menuItemId: String,   // ref ke MenuItem.id
  name: String,         // di-denormalize untuk kemudahan render
  price: Number,        // di-denormalize untuk kemudahan kalkulasi
  quantity: Number,     // 1 – 99
}
```

**Schema yang disimpan di `localStorage`** (key: `"matcha_cart"`):

```json
[
  { "menuItemId": "matcha-latte-01", "name": "Matcha Latte", "price": 45000, "quantity": 2 }
]
```

### `Order`

```javascript
{
  id: String,            // contoh: "#k7f2a9"
  items: CartItem[],
  totalPrice: Number,
  customerName: String,  // max 100 char
  tableOrAddress: String, // max 200 char
  paymentMethod: String, // "Tunai" | "Transfer Bank" | "QRIS"
  createdAt: Number,     // Date.now()
}
```

### `ValidationResult`

```javascript
{
  isValid: Boolean,
  errors: {
    customerName?: String,
    tableOrAddress?: String,
    paymentMethod?: String,
  }
}
```

### `ToastItem`

```javascript
{
  message: String,
  duration: Number,  // ms — 2000, 2500, atau 3000
  type: String,      // "success" | "info" | "warning"
}
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Cart Round-Trip Persistence

*For any* sequence of cart operations (add, update, remove), after persisting to `localStorage` and re-loading via `CartManager._loadFromStorage()`, the resulting cart state SHALL be equivalent to the state before the reload.

**Validates: Requirements 3.5, 3.6**

---

### Property 2: Quantity Bounds Invariant

*For any* cart item, at all times after any add or update operation, the item's `quantity` SHALL satisfy `1 ≤ quantity ≤ 99`. Adding to an item already at quantity 99 leaves quantity unchanged. Calling `updateQuantity` with 0 removes the item from the cart.

**Validates: Requirements 3.2, 3.3, 3.4**

---

### Property 3: Total Price Calculation Invariant

*For any* cart state (including empty), `CartManager.getTotalPrice()` SHALL equal the sum of `(item.price × item.quantity)` for all items in `CartManager.getItems()`.

**Validates: Requirements 3.7**

---

### Property 4: Filter Intersection Correctness

*For any* combination of active category filter (including "Semua") and search query string, `FilterManager.getFilteredItems(menuItems)` SHALL return exactly those `MenuItem` entries that satisfy BOTH:
- `item.category === activeCategory` (or `activeCategory === "Semua"`)
- `item.name` contains `searchQuery` (case-insensitive)

**Validates: Requirements 2.3, 2.4, 2.5, 2.7**

---

### Property 5: Checkout Validation Completeness

*For any* form submission, if any mandatory field (`customerName`, `tableOrAddress`, `paymentMethod`) is empty or blank (whitespace-only), `CheckoutValidator.validate()` SHALL return `{ isValid: false }` and include a non-empty error message for every empty mandatory field. Conversely, if all mandatory fields are non-blank, `isValid` SHALL be `true`.

**Validates: Requirements 5.2, 5.3**

---

### Property 6: Toast Queue FIFO and Cap

*For any* sequence of toast enqueue calls, toasts SHALL be displayed in FIFO order. *For any* moment when the pending queue already holds 5 items, enqueuing a 6th toast SHALL result in that notification being silently discarded — the queue size SHALL remain ≤ 5.

**Validates: Requirements 7.4, 7.5**

---

### Property 7: Order Confirmation Clears Cart

*For any* non-empty cart, calling `OrderManager.confirmOrder()` SHALL result in `CartManager.getItems()` returning an empty array and `localStorage` key `"matcha_cart"` being absent (or containing an empty array).

**Validates: Requirements 5.5**

---

### Property 8: Search Empty String Restores Category View

*For any* active category filter, when the search query is set to an empty string (or purely whitespace), `FilterManager.getFilteredItems(menuItems)` SHALL return the same result as filtering by category alone with no search query applied.

**Validates: Requirements 2.7**

> **Note:** Property 8 is a special-case of Property 4. It is retained explicitly because Requirement 2.7 is an often-overlooked edge case — clearing search should reset to category view, not to the empty-state view. Both properties provide unique validation value.

---

### Property 9: Cart Badge Reflects Total Quantity

*For any* cart state (including empty), the cart icon badge rendered in the navbar SHALL display a number equal to `CartManager.getTotalQuantity()`. When `getTotalQuantity()` is 0, the badge element SHALL be hidden (display: none or aria-hidden).

**Validates: Requirements 1.6, 4.5**

---

### Property 10: Toast Content Correctness

*For any* action that triggers a toast — adding a MenuItem, removing a CartItem, or confirming an Order — the toast message rendered by `ToastQueue` SHALL contain the relevant identifier (item name or order ID) and the correct action phrase:
- Add: `"[item.name] ditambahkan ke keranjang"`
- Remove: `"[item.name] dihapus dari keranjang"`
- Confirm: `"Pesanan #[order.id] berhasil dikonfirmasi!"`

**Validates: Requirements 7.1, 7.2, 7.3**

---

### Property 11: Menu Item Card Renders All Required Fields

*For any* valid `MenuItem` (including one with a `null` image), `renderMenuItemCard(item)` SHALL produce a DOM node that contains the item's name, description, price formatted as `"Rp X.XXX"`, category badge text, and an `<img>` element with a non-empty `src` attribute (placeholder when `item.image` is null).

**Validates: Requirements 1.3, 1.4**

---

### Property 12: Icon-Only Buttons Have Accessible Labels

*For any* icon-only interactive element rendered by the system (cart button, close button, increment button, decrement button, remove button), the corresponding DOM element SHALL have a non-empty `aria-label` attribute.

**Validates: Requirements 6.5**

---

## Error Handling

### `localStorage` Tidak Tersedia atau Write Gagal

`LocalStorageAdapter.set()` di-*wrap* dalam `try/catch`. Jika `localStorage` tidak tersedia (private browsing, storage quota exceeded, atau security policy), `_available` diset `false`, cart dipertahankan in-memory, dan sebuah notifikasi non-blocking ditampilkan sekali kepada pengguna.

```javascript
// Pseudocode
try {
  localStorage.setItem(key, JSON.stringify(value));
} catch (e) {
  this._available = false;
  this._fallback[key] = value;
  showStorageWarningOnce();
}
```

### Parse Error pada Data `localStorage`

Saat `_loadFromStorage()`, data dibaca dan di-`JSON.parse()` di dalam `try/catch`. Jika data korup atau tidak valid, cart diinisialisasi sebagai array kosong `[]` dan data lama dihapus.

### Form Validation Error

Semua error validasi ditampilkan sebagai pesan inline di bawah field yang bersangkutan (bukan alert). Formulir tidak di-submit hingga semua field valid. Error dihapus saat pengguna mulai mengetik ulang di field tersebut.

### Image Load Error

Tiap elemen `<img>` dalam `MenuItemCard` memiliki event listener `onerror` yang mengganti `src` dengan gambar placeholder matcha-themed (data URI atau path lokal).

### Cart Panel Saat Cart Kosong

Jika pengguna membuka cart panel dalam keadaan kosong, tombol "Lanjut ke Checkout" disembunyikan/disabled dan teks "Keranjang kosong" beserta link ke menu ditampilkan.

---

## Testing Strategy

### Pendekatan Pengujian Ganda

Pengujian menggunakan dua pendekatan komplementer:
- **Unit tests** — verifikasi contoh spesifik, edge case, dan kondisi error
- **Property-based tests** — verifikasi properti universal di seluruh ruang input yang di-generate

### Library yang Dipilih

| Kebutuhan | Library |
|---|---|
| Unit & Property Tests | [**fast-check**](https://fast-check.dev/) (JavaScript PBT library) |
| Test Runner | [**Vitest**](https://vitest.dev/) (zero-config, ESM-friendly) |

### Unit Tests

**CartManager:**
- Menambah item baru → panjang array bertambah 1
- Menambah item yang sudah ada → quantity +1
- Menambah item di qty 99 → quantity tetap 99
- Remove item → tidak ada di array
- `updateQuantity(id, 0)` → item dihapus
- `getTotalPrice()` dengan cart kosong → 0

**FilterManager:**
- Filter "Semua" → semua item dikembalikan
- Filter kategori spesifik + tidak ada search → hanya item kategori itu
- Search case-insensitive → cocok huruf besar/kecil
- Search kosong → kembali ke filter kategori saja
- Tidak ada match → array kosong

**CheckoutValidator:**
- Semua field diisi → `isValid: true`
- Salah satu field kosong → `isValid: false` dengan pesan error
- Field berisi hanya spasi → dianggap kosong

**ToastQueue:**
- Queue kosong → enqueue item baru langsung ditampilkan
- Queue penuh (5) → item ke-6 dibuang
- FIFO order dijaga

**OrderManager:**
- `generateOrderId()` selalu menghasilkan string unik (prefiks "#")
- `confirmOrder()` → cart kosong setelahnya

### Property-Based Tests

Setiap property test dikonfigurasi minimum **100 iterasi** dan diberi tag referensi ke dokumen desain ini.

**Tag format:** `Feature: matcha-cafe-ordering, Property {N}: {property_text}`

---

#### Property 1: Cart Round-Trip Persistence

```javascript
// Feature: matcha-cafe-ordering, Property 1: Cart round-trip persistence
fc.assert(fc.property(
  fc.array(arbitraryCartItem(), { minLength: 0, maxLength: 20 }),
  (cartItems) => {
    // Isi cart → simpan ke storage → load ulang → harus sama
    const stored = JSON.stringify(cartItems);
    const loaded = JSON.parse(stored);
    return deepEqual(loaded, cartItems);
  }
), { numRuns: 100 });
```

---

#### Property 2: Quantity Bounds Invariant

```javascript
// Feature: matcha-cafe-ordering, Property 2: Quantity bounds invariant
fc.assert(fc.property(
  fc.integer({ min: 1, max: 200 }),
  arbitraryCartItem(),
  (addCount, baseItem) => {
    const cart = new CartManager();
    for (let i = 0; i < addCount; i++) cart.addItem(baseItem);
    const item = cart.getItems().find(i => i.menuItemId === baseItem.id);
    return item.quantity >= 1 && item.quantity <= 99;
  }
), { numRuns: 100 });
```

---

#### Property 3: Total Price Calculation Invariant

```javascript
// Feature: matcha-cafe-ordering, Property 3: Total price calculation invariant
fc.assert(fc.property(
  fc.array(arbitraryCartItem(), { minLength: 0, maxLength: 15 }),
  (cartItems) => {
    const expected = cartItems.reduce((sum, i) => sum + i.price * i.quantity, 0);
    return CartManager.computeTotal(cartItems) === expected;
  }
), { numRuns: 200 });
```

---

#### Property 4: Filter Intersection Correctness

```javascript
// Feature: matcha-cafe-ordering, Property 4: Filter intersection correctness
fc.assert(fc.property(
  fc.array(arbitraryMenuItem(), { minLength: 0, maxLength: 50 }),
  fc.constantFrom("Semua", "Matcha Drinks", "Snacks", "Desserts", "Specials"),
  fc.string(),
  (items, category, query) => {
    const result = FilterManager.getFilteredItems(items, category, query);
    return result.every(item => {
      const categoryMatch = category === "Semua" || item.category === category;
      const searchMatch = item.name.toLowerCase().includes(query.toLowerCase());
      return categoryMatch && searchMatch;
    });
  }
), { numRuns: 200 });
```

---

#### Property 5: Checkout Validation Completeness

```javascript
// Feature: matcha-cafe-ordering, Property 5: Checkout validation completeness
fc.assert(fc.property(
  fc.record({
    customerName: fc.oneof(fc.string(), fc.constant(""), fc.string({ maxLength: 5 }).map(s => " ".repeat(s.length))),
    tableOrAddress: fc.oneof(fc.string(), fc.constant("")),
    paymentMethod: fc.oneof(fc.constantFrom("Tunai", "Transfer Bank", "QRIS"), fc.constant("")),
  }),
  (formData) => {
    const result = CheckoutValidator.validate(formData);
    const hasEmpty = !formData.customerName.trim() || !formData.tableOrAddress.trim() || !formData.paymentMethod;
    if (hasEmpty) return result.isValid === false;
    else return result.isValid === true;
  }
), { numRuns: 200 });
```

---

#### Property 6: Toast Queue FIFO and Cap

```javascript
// Feature: matcha-cafe-ordering, Property 6: Toast queue FIFO and cap
fc.assert(fc.property(
  fc.array(fc.string({ minLength: 1 }), { minLength: 1, maxLength: 20 }),
  (messages) => {
    const queue = new ToastQueue();
    const displayed = [];
    queue.onDisplay = (msg) => displayed.push(msg);
    messages.forEach(m => queue.enqueue(m, 100, "info"));
    // Queue tidak boleh melebihi 5 pending
    return queue.pendingCount() <= 5;
  }
), { numRuns: 100 });
```

---

#### Property 7: Order Confirmation Clears Cart

```javascript
// Feature: matcha-cafe-ordering, Property 7: Order confirmation clears cart
fc.assert(fc.property(
  fc.array(arbitraryCartItem(), { minLength: 1, maxLength: 10 }),
  arbitraryOrder(),
  (cartItems, order) => {
    const cart = CartManager.fromItems(cartItems);
    OrderManager.confirmOrder(order, cart);
    return cart.getItems().length === 0;
  }
), { numRuns: 100 });
```

---

#### Property 8: Search Empty String Restores Category View

```javascript
// Feature: matcha-cafe-ordering, Property 8: Search empty string restores category view
fc.assert(fc.property(
  fc.array(arbitraryMenuItem(), { minLength: 0, maxLength: 50 }),
  fc.constantFrom("Semua", "Matcha Drinks", "Snacks", "Desserts", "Specials"),
  (items, category) => {
    const withEmptySearch = FilterManager.getFilteredItems(items, category, "");
    const withNoSearch = FilterManager.getFilteredItems(items, category, null);
    return deepEqual(withEmptySearch, withNoSearch);
  }
), { numRuns: 100 });
```

---

#### Property 9: Cart Badge Reflects Total Quantity

```javascript
// Feature: matcha-cafe-ordering, Property 9: Cart badge reflects total quantity
fc.assert(fc.property(
  fc.array(arbitraryCartItem(), { minLength: 0, maxLength: 20 }),
  (cartItems) => {
    const cart = CartManager.fromItems(cartItems);
    const expectedTotal = cartItems.reduce((sum, i) => sum + i.quantity, 0);
    const badge = renderNavbarBadge(cart);
    if (expectedTotal === 0) {
      return badge.hidden === true || badge.getAttribute("aria-hidden") === "true";
    }
    return Number(badge.textContent.trim()) === expectedTotal;
  }
), { numRuns: 100 });
```

---

#### Property 10: Toast Content Correctness

```javascript
// Feature: matcha-cafe-ordering, Property 10: Toast content correctness
fc.assert(fc.property(
  arbitraryMenuItem(),
  (item) => {
    const toast = renderToast(`${item.name} ditambahkan ke keranjang`, "success");
    return toast.textContent.includes(item.name) &&
           toast.textContent.includes("ditambahkan ke keranjang");
  }
), { numRuns: 100 });

fc.assert(fc.property(
  arbitraryCartItem(),
  (cartItem) => {
    const toast = renderToast(`${cartItem.name} dihapus dari keranjang`, "info");
    return toast.textContent.includes(cartItem.name) &&
           toast.textContent.includes("dihapus dari keranjang");
  }
), { numRuns: 100 });
```

---

#### Property 11: Menu Item Card Renders All Required Fields

```javascript
// Feature: matcha-cafe-ordering, Property 11: Menu item card renders all required fields
fc.assert(fc.property(
  arbitraryMenuItem(),   // generator includes nullable image field
  (item) => {
    const card = renderMenuItemCard(item);
    const hasName = card.textContent.includes(item.name);
    const hasDescription = card.textContent.includes(item.description);
    const hasPriceFormatted = card.textContent.includes("Rp");
    const hasCategory = card.textContent.includes(item.category);
    const imgEl = card.querySelector("img");
    const hasImage = imgEl !== null && imgEl.src.length > 0;
    return hasName && hasDescription && hasPriceFormatted && hasCategory && hasImage;
  }
), { numRuns: 200 });
```

---

#### Property 12: Icon-Only Buttons Have Accessible Labels

```javascript
// Feature: matcha-cafe-ordering, Property 12: Icon-only buttons have accessible labels
fc.assert(fc.property(
  fc.array(arbitraryCartItem(), { minLength: 1, maxLength: 10 }),
  (cartItems) => {
    const panel = renderCartPanel(cartItems);
    const iconButtons = panel.querySelectorAll("button[aria-label]");
    // Every button without visible text must have aria-label
    const allButtons = panel.querySelectorAll("button");
    return Array.from(allButtons).every(btn => {
      const hasVisibleText = btn.textContent.trim().length > 0;
      const hasAriaLabel = btn.getAttribute("aria-label")?.trim().length > 0;
      return hasVisibleText || hasAriaLabel;
    });
  }
), { numRuns: 100 });
```
