# Jinja and text styles in PDF Forms

Use Jinja to choose **what a field prints**. Use **Style** or **Override Style** to set the font and size. PDF Forms treats HTML tags as text and does not apply CSS.

## Print one digit per box

Suppose a **PDF Doc** record has a field named `nid` with the text `12345678912345`. To print the first digit from the left, enter this expression in **Value**.

```jinja
{{ nid[:1] }}
```

1. Open the template in **PDF Forms**.
2. In **Mapping Fields**, select the leftmost box, such as **nid1**.
3. Set **Value Type** to **Jinja**.
4. Paste the expression into **Value**.
5. Save the template.
6. In **Preview**, select a record and check that the first box shows `1`.
7. Select **Download PDF** to check the finished form.

**Which name goes inside the braces?** Use the field name from the source record. Here, `nid1` labels the destination box. PDF Forms supplies `nid` directly to Jinja. Skip the `doc.` prefix and `get_value()`.

### Choose the mapping by the number of fields

If one field spans 14 cells, map it once with `{{ nid }}`. This type of PDF field is called a *comb*. It puts one character in each cell and cuts off extra characters.

If each box has its own mapping, use a different slice for each box. Positions start at zero. A slice includes the start position and stops before the end position.

| Box from the left | Value | Result |
| --- | --- | --- |
| First | `{{ nid[0:1] }}` | `1` |
| Second | `{{ nid[1:2] }}` | `2` |
| Third | `{{ nid[2:3] }}` | `3` |
| Fourteenth | `{{ nid[13:14] }}` | `5` |

Keep IDs as text to preserve leading zeros. A slice past the end of a short string returns empty text.

## Format field values

Use `{{ ... }}` to print a result. Use `{% ... %}` for instructions such as setting a variable. Each field runs its own template.

### Split, combine, or mask an ID

These examples use the same 14 digits. Paste one expression into each **Value** field.

| Goal | Value | Result |
| --- | --- | --- |
| First six digits | `{{ nid[:6] }}` | `123456` |
| Remaining digits | `{{ nid[6:] }}` | `78912345` |
| Last four digits | `{{ nid[-4:] }}` | `2345` |
| Two groups | `{{ nid[:6] }}-{{ nid[6:] }}` | `123456-78912345` |
| Show only the last four | `**** {{ nid[-4:] }}` | `**** 2345` |

### Handle missing values

If the field can be missing, blank, or null, use an empty string before slicing. The `string` filter also lets you slice a numeric value.

```jinja
{% set digits = (nid or "") | string | trim -%}
{{ digits[:1] }}
```

To print a fallback, set **Default value** to **Text** and enter `N/A`. To use another field, switch **Default value** to **Jinja** and enter `{{ name }}`. Leave the default empty for unused digit boxes.

### Use other fields

Replace the example names with keys from the record in **Preview**.

- **Name** — `{{ full_name | trim | upper }}` turns `  Sara Ali  ` into `SARA ALI`.
- **Date** — `{{ frappe.utils.formatdate(posting_date, "dd-MM-yyyy") }}` prints `14-12-2026` for `2026-12-14`.
- **Checkbox** — `{{ 1 if approved else 0 }}` checks the box when a Check field named `approved` is set.
- **First child row** — `{{ items[0].item_name if items else "" }}` prints the first item name or leaves the field blank.

If a field is blank, try `{{ nid }}` first. Check the spelling in **Preview**. A trailing pipe such as `{{ nid | }}` is incomplete. A pipe must have a filter after it.

## Set fonts and check text direction

### Choose a font and size

1. Open **Style** to set the template defaults for **Font** and **Font Size**.
2. To change one field, open it in **Mapping Fields**.
3. Turn on **Override Style**.
4. For an ID, try **Courier** at **12** points.
5. Save and download the PDF to check the fit.

A field override takes priority. Otherwise, PDF Forms uses the font and size specified by the original PDF when available. Template defaults fill in missing settings. Comb fields can shrink text to fit.

### Arabic, English, and numbers

**Direction** controls reading order. **Alignment** controls where text sits in a box. Right alignment alone cannot make Arabic letters join correctly.

| Content | How to map it |
| --- | --- |
| Left-to-right (LTR) ID | Use `{{ nid }}`. Keep the digits in their original order. |
| Right-to-left (RTL) Arabic name | Use `{{ full_name }}` with the name in its original order. Check the letters in the downloaded PDF. |
| Arabic label with an LTR ID | Keep the label on the source PDF. Map the digits to a separate field. |
| Separate boxes numbered from the right | Select boxes by position. If the first digit belongs on the left, put `{{ nid[:1] }}` in the leftmost box. |

PDF Forms has no field setting for RTL, LTR, or text alignment. For an existing fillable field, set its alignment in a PDF editor before upload. Create a new template if you change the source PDF.

### Check the downloaded PDF

- **Tags appear in the field.** `<b>{{ nid }}</b>` prints the tags. Remove the tags. The same limit applies to `dir`, inline CSS, and `<style>`.
- **Squares replace letters.** The font may lack Arabic characters. Try a source PDF with an embedded font that supports Arabic.
- **Letters appear separate or in the wrong order.** A font alone cannot guarantee correct shaping or direction. Do not reverse the text. Check the HTML option below.

## Use CSS in a separate Frappe Print Format

Use this option when you need HTML layout, CSS, or explicit text direction. It creates a separate print layout. It does not fill the uploaded PDF.

1. Create a **Print Format** for **PDF Doc** with a new name.
2. Enable **Custom Format**.
3. Set **Print Format Type** to **Jinja**.
4. Paste the first block into **HTML**.
5. Paste the second block into **Custom CSS**.
6. Save the format and select it when you print the record.

### HTML

This example defaults to Arabic. If the record has a `language` field, `ar` selects Arabic and `en` selects English. The ID always reads left to right. The `e` filter escapes its value for HTML.

```html
{% set ar = (doc.language or "ar") == "ar" %}
<div class="id-line" dir="{{ 'rtl' if ar else 'ltr' }}"
     lang="{{ 'ar' if ar else 'en' }}">
  <span>{{ "الرقم القومي" if ar else "National ID" }}</span>
  <span class="id-number" dir="ltr">{{ (doc.nid or "") | e }}</span>
</div>
```

### Custom CSS

```css
.id-line { font-size: 14pt; color: #17365d; }
.id-line[dir="rtl"] { text-align: right; }
.id-line[dir="ltr"] { text-align: left; }
.id-number {
  display: inline-block;
  font-family: monospace;
  letter-spacing: 1px;
}
```

Check the print preview and the downloaded PDF. The Arabic label should sit on the right and the English label on the left. Both should show `12345678912345` in the same order.

To fix the language for every record, replace the first line with `{% set ar = true %}` for Arabic or `{% set ar = false %}` for English.
