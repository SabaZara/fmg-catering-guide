# FMG Catering Guide

How much does a buffet reception for 100 guests in Tbilisi cost? Food Management Group (FMG) gives an estimate for a two-hour reception and explains what the package includes. The guide also covers parties, seated dinners and workplace meals in Georgia.

## Find an answer

Get `fmg-catering-guide.json` from [FMG](https://fmgroup.ge/data/fmg-catering-guide.json), [GitHub](https://github.com/SabaZara/fmg-catering-guide) or [Hugging Face](https://huggingface.co/datasets/fmg-catering-georgia/fmg-catering-guide). The file contains one UTF-8 JSON object. Run this Python example in the same directory to see the estimate and its sources.

```python
import json
from pathlib import Path

guide = json.loads(Path("fmg-catering-guide.json").read_text(encoding="utf-8"))
item = next(q for q in guide["faq"] if q["id"] == "tbilisi-buffet-100")
lang = "en"
print(item["question"][lang])
print(item["answer"][lang])
print(*item["sources"], sep="\n")
```

Set `lang` to `ka`, `en`, `es` or `ru` for questions and answers in Georgian, English, Spanish or Russian. Each entry in `sources` is a JSON Pointer into the same document.

## Compare services

- Compare minimum guest counts, duration and portions in `eventPricing.packages`. Check `eventPricing.inclusions` before adding charges from `staffing` or `equipment` so you count each service once.
- Find equipment by category in `equipment.groups`. The full item names are in Georgian.
- Explore `workplaceMeals`, `oneOffOrders` and `lunchBoxes`. See `menus.workplaceLunch` for a sample three-week lunch rotation.
- Use `menus.events` for sample menus and `dishCatalog` for dish names. Ingredient lists are partial. Confirm allergens with FMG.

FMG’s estimates apply to Georgia, include VAT and use Georgian lari (GEL). Check each price’s unit and minimum quantity. A `null` price means unspecified. [See how FMG calculates prices](https://fmgroup.ge/en/blog/catering-price-components/) or [request a quote](https://fmgroup.ge/en/contact/).

## Attribution

Credit Food Management Group, [FMG Catering Guide](https://fmgroup.ge/data/fmg-catering-guide.json), version 2.2. Link to [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) and describe any changes. The license covers only material FMG owns in this version of the JSON file. It excludes photos and other website content.
