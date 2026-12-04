# Mobile visual integrity

Plan: masthead wraps; index becomes single column, then native chapter links. Art remains full 8:5 in each chapter at <=959px, short-height screens and reduced motion. Captions outside the art; no overlay. Desktop uses max-height on the sticky gallery plate. Static artwork and text are present even without JavaScript.

Source inspection: all three article IDs, anchor targets, SVG symbols and complete HTML verified from GitHub; no third-party runtime assets. Browser screenshots, touch, keyboard, text zoom, spacing, contrast, fallback and scroll reversal not tested in this environment (container cannot resolve GitHub). No visual QA pass is asserted.

Required next review: 320, 390, 640, 768, 1024, 1440 CSS px; short landscape; every chapter in both directions; reduced motion, JS disabled, keyboard, 200% text sizing, 320px reflow, text-spacing override. Run Design OS gates against checked-out commit after capturing screenshots.