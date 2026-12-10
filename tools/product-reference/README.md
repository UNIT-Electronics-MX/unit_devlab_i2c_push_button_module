# DevLab I2C Push Button Module product reference source

This manual covers the UE0168 Push Button Module. The chapters in `chapters/` follow the order in `book.yml`.

Build the manual with Pandoc and a supported PDF renderer (WeasyPrint or Chrome/Chromium):

```bash
./tools/product-reference/build.sh
```

The script writes Markdown, DOCX, HTML, and PDF to `build/product-reference/`. Pass an output directory as the first argument to build elsewhere. Keep the generated Markdown next to its `assets/` directory.

The manual uses resized copies of the UE0168 [board views, pinout, topology, and dimensions](../../hardware/resources/) and a rendered copy of its [Rev 1.0 schematic](../../hardware/unit_sch_v_1_0_0_ue0168_devlab_i2c_push_button_module.pdf). The [hardware directory](../../hardware/README.md) links to the original drawings and CAD model. The [DevLab_Button library](https://github.com/UNIT-Electronics-MX/unit_devlab_button_library) documents the DDP command and Arduino API.

## Figure sizes

Use these widths in chapter image attributes: board views up to 4.25 in, technical drawings 6.2 in, pinouts 5.4 in, block and protocol diagrams 6 in, connection guides 5.8 in, and software screenshots 2.6 in. Limit portrait board views to about 2.6 in high and preserve the original aspect ratio.

## Chapter pagination

Let subsections flow across pages. Reserve explicit page breaks for chapters or full-page figures that need a separate layout.
