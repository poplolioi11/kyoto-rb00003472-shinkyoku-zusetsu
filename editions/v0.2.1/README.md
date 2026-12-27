# 診極圖説（江戶時代抄本，京都大學 シ/542） / Shinkyoku zusetsu [Illustrated Diagnostic Observations]: Transcription Dataset

## v0.2.1 定點補校 / Targeted corrections

本版由 AI 參照前版及原圖，補校 1 處。前版校記與相關統計保留原貌。未經人工全文複核或專家審定。

This edition records targeted AI review of the cited images with earlier readings visible. The original review logs are historical. No human verification or accuracy assessment is claimed.

[補校表](ERRATA.md) · [前版 v0.2.0](https://doi.org/10.5281/zenodo.24405227) · [逐項紀錄](errata.json)

《診極圖説》（Shinkyoku zusetsu）是瀨丘長圭的漢文診察書，保存彩繪腹部圖說，以及觀察不同年齡患者病程的個別病例。底本為京都大學附屬圖書館富士川文庫シ/542 的江戶時代抄本，抄寫年未詳。館目著錄二卷二冊，原件內題見上、中、下三卷。

Shinkyoku zusetsu is an illustrated Literary Chinese work on diagnostic observations by Seoka Chōkei. It includes colored abdominal illustrations and individual case accounts describing patients of different ages. This dataset follows the undated Edo-period Fujikawa Collection manuscript シ/542 at Kyoto University. Its catalogue entry describes two volumes and two physical books; the manuscript headings distinguish upper, middle, and lower sections.

## 前版紀錄 / Previous review · V0.2.0

全套38幅均編目。第4至36幅收序、病例、卷首卷尾及彩圖的圖題、可辨文字與原圖定位。公開文字有局部省錄，逐處標記。比對未見初稿的本機 OCR 候選後，回圖裁定採用 47 筆訂正。未定讀法及部分小字、訓點留待覆核。

All 38 scans are indexed. Scans 4–36 include prefatory text, cases, internal volume titles, and source-locatable figure captions and labels. Local omissions are marked in the public text. Independent local OCR candidates were compared with the initial transcription. Targeted source-image review adopted 47 corrections. Some readings, small notes, and reading marks still need review.

## 資料與原件 / Data and source

TXT 供逐欄閱讀，JSON 保留來源欄位，TEI XML 提供文字層與影像對應。疑字在文字層與定位層保存。影像由館方 IIIF 取用。

The TXT, JSON and TEI XML share scan and column references. Source images are available through the library’s IIIF service.

[館方書目 / Catalogue](https://rmda.kulib.kyoto-u.ac.jp/item/rb00003472) · [IIIF](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00003472/manifest.json)

## 方法與覆核 / Methods and review

由 AI 依固定館方影像逐欄讀字，保留原字、版面與疑讀。版面編碼保留由右至左的讀序、圖中文字與疑字位置，文字版包含局部省錄標記。人類全文雙校、專家審定、同儕審查及準確率量測尚未進行。實際模型識別與使用量未知。此資料公開供比對與引用，處理程式及影像另存。

An AI assistant transcribed the fixed source images column by column, preserving source forms, layout and uncertain readings. The layout representation preserves right-to-left column order, figure labels, and unresolved readings. Local omissions are marked in the transcription. Human proofreading, expert review, peer review and accuracy measurement are pending. The actual model identifiers and usage are unknown.

## 相關研究 / Related scholarship

- [Kyoto University copy シ/543, a separately catalogued witness](https://rmda.kulib.kyoto-u.ac.jp/item/rb00003473)

## 引用及訂正 / Citation and corrections

曲宸宇（Chu, Chen-Yu）整理。引用本版請參考 [CITATION.cff](CITATION.cff)。如有可比對的字形，請附館方影像編號與欄位於 [Issues](https://github.com/poplolioi11/kyoto-rb00003472-shinkyoku-zusetsu/issues)。權利範圍見 [LICENSE.md](LICENSE.md)。
