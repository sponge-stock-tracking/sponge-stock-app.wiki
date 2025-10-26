# Veri Modeli & ERD

Bu bölüm veri modeli ve tablo ilişkilerini içermektedir.

---

## Temel Tablolar
- SpongeType
- StockEntry
- StockExit
- User

---

## ERD Taslağı

İlişkiler:
- SpongeType 1—N StockEntry
- SpongeType 1—N StockExit
- User 1—N Operations

Görsel daha sonra eklenecektir.

---

### Veri Alanları (Örnek)

| Tablo | Alan | Tip | Açıklama |
|------|------|-----|----------|
| SpongeType | density | Integer | 18–35 |
| SpongeType | hardness | Enum | Soft/Hard/Standard |
| StockEntry | amount | Float | m³ veya adet |
| ... | ... | ... | ... |
