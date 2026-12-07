Analyzed categories.json:L1-9
Ran list schema files
Analyzed AdminCompaniesPage.tsx:L1-120
Analyzed PartnersPage.tsx:L1-120
Analyzed admin.py:L1-115
Analyzed tenancy.py:L1-118
Analyzed common.py:L1-49

Here is the already-seeded demo chain in [seed.py](file:///e:/PROJECT/yaminii/True-Trace/TrueTrace/backend/scripts/seed.py#L140-L318), followed by **3 ready-to-use sample brand companies** across different categories from [categories.json](file:///e:/PROJECT/yaminii/True-Trace/TrueTrace/backend/fixtures/categories.json). Every GSTIN and E.164 phone below follows the validation rules in [security.py](file:///e:/PROJECT/yaminii/True-Trace/TrueTrace/backend/src/productensure/core/security.py#L21-L22) and has no collisions with the seeded data.

---

### Already Seeded (from `scripts.seed --demo`, password: `TrueTraceDemo#2026`)
- **Category:** `Automotive Lubricants`
- **Manufacturer:** `Apex Lubricants Pvt Ltd` · `27AABCA1234A1Z5` · Mumbai, Maharashtra · `mfr@apexlubricants.local` · `+919800000001`
- **Distributor:** `Metro Regional Distributors` · `27AABCM2222B1Z3` · Mumbai, Maharashtra · `dist@metrodist.local` · `+919800000002`
- **Supplier:** `City Bulk Suppliers` · `27AABCC3333C1Z1` · Pune, Maharashtra · `sup@citybulk.local` · `+919800000003`
- **Dealer:** `Prime Auto Dealers` · `27AABCP4444D1Z9` · Nashik, Maharashtra · `dealer@primeauto.local` · `+919800000004`
- **Retailer:** `Star Auto Mart` · `27AABCS5555E1Z7` · Thane, Maharashtra · `retailer@starautomart.local` · `+919800000005`

---

### Sample Company 1: MedCore Pharma Pvt Ltd (`Pharmaceuticals`)

| Tier | Company Name | GSTIN | City, State | Email | Mobile (E.164) |
|---|---|---|---|---|---|
| `MANUFACTURER` | MedCore Pharma Pvt Ltd | `24AABCM1001A1Z5` | Ahmedabad, Gujarat | `admin@medcore.example` | `+919811010001` |
| `DISTRIBUTOR` | Western Meditech Distributors | `27AABCW1002B1Z3` | Pune, Maharashtra | `dist1@medcore-chain.example` | `+919811010002` |
| `DISTRIBUTOR` | Central Pharma Logistics | `23AABCC1003B1Z4` | Indore, Madhya Pradesh | `dist2@medcore-chain.example` | `+919811010003` |
| `SUPPLIER` | Sahyadri Pharma Suppliers | `27AABCS1004C1Z1` | Nashik, Maharashtra | `sup1@medcore-chain.example` | `+919811010004` |
| `SUPPLIER` | Narmada MedSupply Co | `24AABCN1005C1Z2` | Vadodara, Gujarat | `sup2@medcore-chain.example` | `+919811010005` |
| `DEALER` | Deccan Healthcare Dealers | `36AABCD1006D1Z9` | Hyderabad, Telangana | `dlr1@medcore-chain.example` | `+919811010006` |
| `DEALER` | Konkan Medical Dealers | `27AABCK1007D1Z8` | Nagpur, Maharashtra | `dlr2@medcore-chain.example` | `+919811010007` |
| `RETAILER` | CarePlus Chemist & Mart | `36AABCC1008E1Z7` | Secunderabad, Telangana | `ret1@medcore-chain.example` | `+919811010008` |
| `RETAILER` | Arogya Pharmacy Hub | `24AABCA1009E1Z6` | Surat, Gujarat | `ret2@medcore-chain.example` | `+919811010009` |

---

### Sample Company 2: PureGlow Consumer Goods Ltd (`FMCG & Personal Care`)

| Tier | Company Name | GSTIN | City, State | Email | Mobile (E.164) |
|---|---|---|---|---|---|
| `MANUFACTURER` | PureGlow Consumer Goods Ltd | `29AABCP2001A1Z4` | Bengaluru, Karnataka | `brand@pureglow.example` | `+919822020001` |
| `DISTRIBUTOR` | Southern FMCG Distributors | `33AABCS2002B1Z2` | Chennai, Tamil Nadu | `dist1@pureglow-chain.example` | `+919822020002` |
| `DISTRIBUTOR` | Deccan Consumer Distributors | `29AABCD2003B1Z5` | Mysuru, Karnataka | `dist2@pureglow-chain.example` | `+919822020003` |
| `SUPPLIER` | Kaveri Wholesale Suppliers | `33AABCK2004C1Z8` | Coimbatore, Tamil Nadu | `sup1@pureglow-chain.example` | `+919822020004` |
| `SUPPLIER` | Tungabhadra Trade Suppliers | `29AABCT2005C1Z7` | Hubballi, Karnataka | `sup2@pureglow-chain.example` | `+919822020005` |
| `DEALER` | Malabar Retail Dealers | `32AABCM2006D1Z6` | Kochi, Kerala | `dlr1@pureglow-chain.example` | `+919822020006` |
| `DEALER` | Coromandel Bazaar Dealers | `33AABCC2007D1Z3` | Madurai, Tamil Nadu | `dlr2@pureglow-chain.example` | `+919822020007` |
| `RETAILER` | FreshBasket Supermart | `32AABCF2008E1Z4` | Thrissur, Kerala | `ret1@pureglow-chain.example` | `+919822020008` |
| `RETAILER` | DailyNeeds Hypermarket | `29AABCD2009E1Z1` | Mangaluru, Karnataka | `ret2@pureglow-chain.example` | `+919822020009` |

---

### Sample Company 3: VoltEdge Electronics India Pvt Ltd (`Consumer Electronics`)

| Tier | Company Name | GSTIN | City, State | Email | Mobile (E.164) |
|---|---|---|---|---|---|
| `MANUFACTURER` | VoltEdge Electronics India Pvt Ltd | `07AABCV3001A1Z2` | New Delhi, Delhi | `admin@voltedge.example` | `+919833030001` |
| `DISTRIBUTOR` | Northern Tech Distributors | `09AABCN3002B1Z9` | Noida, Uttar Pradesh | `dist1@voltedge-chain.example` | `+919833030002` |
| `DISTRIBUTOR` | Eastern Circuit Distributors | `19AABCE3003B1Z6` | Kolkata, West Bengal | `dist2@voltedge-chain.example` | `+919833030003` |
| `SUPPLIER` | Indus Gadget Suppliers | `06AABCI3004C1Z7` | Gurugram, Haryana | `sup1@voltedge-chain.example` | `+919833030004` |
| `SUPPLIER` | Ganga Tech Suppliers | `09AABCG3005C1Z4` | Lucknow, Uttar Pradesh | `sup2@voltedge-chain.example` | `+919833030005` |
| `DEALER` | Rajputana Mobility Dealers | `08AABCR3006D1Z5` | Jaipur, Rajasthan | `dlr1@voltedge-chain.example` | `+919833030006` |
| `DEALER` | Doaba Electronics Dealers | `03AABCD3007D1Z8` | Ludhiana, Punjab | `dlr2@voltedge-chain.example` | `+919833030007` |
| `RETAILER` | PixelZone Electronics Store | `08AABCP3008E1Z3` | Udaipur, Rajasthan | `ret1@voltedge-chain.example` | `+919833030008` |
| `RETAILER` | SmartHub Digital Retail | `07AABCS3009E1Z1` | New Delhi, Delhi | `ret2@voltedge-chain.example` | `+919833030009` |

---

### Quick Tip for Entering Them in the UI
- **Manufacturers:** Create them as Super Admin (`admin@productensure.local`) in [`AdminCompaniesPage`](file:///e:/PROJECT/yaminii/True-Trace/TrueTrace/frontend/src/features/admin/AdminCompaniesPage.tsx) (`/admin/companies`).
- **Downstream Partners (`DISTRIBUTOR`, `SUPPLIER`, `DEALER`, `RETAILER`):** Sign in as each Manufacturer (or upstream partner) and add them in [`PartnersPage`](file:///e:/PROJECT/yaminii/True-Trace/TrueTrace/frontend/src/features/partners/PartnersPage.tsx#L33-L61) (`/manufacturer/partners` or `/custody/partners`), or invite Retailers via `/onboarding`. *(Note: Dealers create invite links rather than using Add Partner directly.)*

If you'd like me to add these 3 chains directly into [seed.py](file:///e:/PROJECT/yaminii/True-Trace/TrueTrace/backend/scripts/seed.py) (or a separate script) and seed your database with them, just let me know!
