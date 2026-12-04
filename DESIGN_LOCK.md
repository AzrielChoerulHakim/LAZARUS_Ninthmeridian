# Ninth Meridian — baseline terkunci, revisi identitas 2

Status LOCKED setelah revisi yang diotorisasi pemilik pada 4 Desember 2026. Baseline sebelumnya: `dcb14aeb9658066d02db6e495b5ff84ca8cdfbe6`. Entry point index.html.

Folio fotografer dokumenter: komposisi seperti catatan kuratorial, pembaca menilai bingkai, jarak dan kontras.

Tipografi: Bodoni Moda / Arial. Palet dan mekanisme visual utama dipertahankan. Perubahan hanya pematangan profil, artefak ilustratif, diksi, hierarki type, serta koreksi teknis yang terkait. Jangan redesign atau mengganti identitas tanpa instruksi eksplisit. Tidak ada klaim klien nyata. Lihat TYPE_SPEC.md dan TONE_OF_VOICE.md untuk keputusan terbaru. Dokumen kontrak lama jika ada merupakan arsip historis. Penguncian bukan branch protection, dan bukan pengesahan QA. Browser, pemuatan foto/font, serta visual QA belum dinyatakan lolos.

## Revisi komposisi visual r3
Otorisasi pemilik 4 Desember 2026: Use actual 3:2 source ratio for cover and central photo; the portrait iris uses actual 4000:6016. Mask only the photographic plane, with captions outside the stage. Open film-strip controls, remove mat rectangles, reduce hero parallax and sticky height on constrained viewport.
Baseline sebelumnya: `f33eeac9369f43580aab80c483c27dc36567f7e1`. Palet, type family, substansi dan interaksi dominan dipertahankan. QA visual manual belum disahkan.

## R4 — owner-authorized cinematic scroll
# Cinematic scroll r4
Owner requested more scroll animation, retaining composition, images, typography and palette. Previous baseline c9541d9b3d25f065d3cbb3412d21c457ceb1b55e.
Opening shot: restrained scroll-linked zoom and exposure. Main frame: continuous mask and lens transit, three direct controls (fixed selector scope), progress rail. Closing iris: independent scroll-linked aperture and lens. Sticky track only when measured content fits viewport; no intercept, short screen normal flow, reduced-motion direct static frame selections. Layout/height updates via ResizeObserver and one rAF scheduler, no animation on hidden text. Source inspiration: uploaded Ninth-Meridian-Standalone.html opening/frame/iris, independently authored implementation. Commons preview URL corrected to 1024px for Mario Calvo. Photo loading, visual motion and mobile screenshots not manually verified. Browser test configured.
