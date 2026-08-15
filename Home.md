# Tracking Number Data Wiki

Reference documents with data supporting the detection logic

## USPS

**[Publication 199 — IMpb Implementation Guide](Publication-199-v35-2026-07-02.pdf)** (v35, July 2026) — [PostalPro](https://postalpro.usps.com/pub199)
Every current USPS package barcode. Appendix J Table 1 has the twenty constructs and their field widths, Table 2 the channel application identifiers.
→ [USPS IMpb C](https://trackingnumber.fyi/format/usps/usps_impb_c), [USPS IMpb N](https://trackingnumber.fyi/format/usps/usps_impb_n)

**[Publication 91 — Confirmation Services Technical Guide](https://github.com/jkeen/tracking_number_data/files/9955467/pub91.pdf)** (2004)
The pre-IMpb barcode. Service type code, DUNS number, package ID. MOD 10 worked by hand on p35, service type codes on p68.
→ [USPS 20](https://trackingnumber.fyi/format/usps/usps_20), [USPS Legacy](https://trackingnumber.fyi/format/usps/usps_legacy), [MOD 10](https://trackingnumber.fyi/algorithm/mod10)

**[Publication 109 — Extra Services Technical Guide](https://github.com/jkeen/tracking_number_data/files/9955468/Publication.109.-.Extra.Services.Technical.Guide.-.USPS.com.pdf)**

**[Publication 97 — Priority Mail Express Manifesting](https://github.com/jkeen/tracking_number_data/files/11472991/pub97.pdf)** (2017)

**[J-8 — MOD 10 Check Character Calculations](https://github.com/jkeen/tracking_number_data/files/11472990/J-8.MOD.10.Check.Character.Calculations.pdf)**
→ [MOD 10](https://trackingnumber.fyi/algorithm/mod10)

**[J-9 — MOD 11 Check Character Calculation](https://github.com/jkeen/tracking_number_data/files/11472989/J-9.MOD.11.Check.Character.Calculation.pdf)**

## FedEx

**[Ground Barcode Guide](https://github.com/jkeen/tracking_number_data/files/9955462/barcode_guide.pdf)**, **[Ground Label Layout Specification](https://github.com/jkeen/tracking_number_data/files/9955465/FedEx_Ground_Label_Layout_Specification.pdf)**
→ [Ground](https://trackingnumber.fyi/format/fedex/fedex_ground), [Ground 96](https://trackingnumber.fyi/format/fedex/fedex_ground_96), [Ground GSN](https://trackingnumber.fyi/format/fedex/fedex_ground_gsn), [Ground SSCC-18](https://trackingnumber.fyi/format/fedex/fedex_ground_sscc_18)

**[Express Thermal Label](https://github.com/jkeen/tracking_number_data/files/9955463/Express_Thermal_Label.pdf)**
→ [Express 12](https://trackingnumber.fyi/format/fedex/fedex_12), [Express 34](https://trackingnumber.fyi/format/fedex/fedex_34), [ASTRA 32](https://trackingnumber.fyi/format/fedex/fedex_astra_32)

**[Service Guide 2022](https://github.com/jkeen/tracking_number_data/files/9955458/Service_Guide_2022.pdf)**

**[SmartPost FAQs](https://github.com/jkeen/tracking_number_data/files/9955464/FAQs.FedEx.SmartPost.pdf)**
SmartPost numbers are plain IMpb barcodes with nothing identifying FedEx, so there is no SmartPost format.
→ [USPS IMpb C](https://trackingnumber.fyi/format/usps/usps_impb_c)

---

The wiki is a git repo: `https://github.com/jkeen/tracking_number_data.wiki.git`. Commit documents to it directly — the older files above are on GitHub's attachment host, which only the web editor can write to.
