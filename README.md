# 《鍼灸指掌》（今邨了菴著，元治元年，敬業館藏版，千葉大學附屬圖書館亥鼻分館，國書 300054929） / Shinkyū shishō — Illustrated Acupuncture and Moxibustion in Edo Japan (Imamura Ryōan, 1864, Chiba 73193)

《鍼灸指掌》是今村了庵的針灸圖書，千葉大學藏本 73193 見返題「今邨了菴著」「敬業館藏」。本書以漢文序、例言和圖說呈現江戶末期的醫學知識。上欄直排說明與下欄轉向的人體圖和穴名並置，可供比較日文片假名、漢文和醫學圖像如何共同組織版面。

一冊 36 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Shinkyū shishō is an illustrated book on acupuncture and moxibustion by Imamura Ryōan, dated 1864. Chiba University Library copy 73193 juxtaposes a preface in Literary Chinese with illustrated entries in Japanese. Upright text and rotated diagrams share the same page. The labels and katakana glosses provide evidence for the study of medical terminology, illustration and reading practices in late Edo Japan.

All 36 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300054929-shinkyu-shisho/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054929) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054929/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054929-shinkyu-shisho)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[分幅文字](reading.txt)　[無幅號文字 · One line per column](continuous.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

先讀 003 的題頁、序與 005 起的例言，再對讀 008 起的圖說。圖上方的文字多直讀，圖旁文字則隨圖轉向。查 022 的足部圖說時，右面順時針轉九十度，左面逆時針轉九十度。029 左面起有兩篇跋，031 左面起列著述目錄。034 與 035 右面同為目錄末尾及刊記，兩幅各留九欄。閱讀版只用 034，共 1,982 個文字單元。035 左下翻角可見筆跡與印痕，未強行釋讀。

[欄位位置](column-locations.json) 記錄每個單元的原圖區域與順時針轉角。先以幅號查左右面 R、L，再按 id 對讀。009L27 內另分出 009L53，014 右面一框分錄，017L07 跨兩個實欄。028 右面第十實欄的短題「七穴灸」初錄缺，覆核版補在 028R10 欄首。slice_0based 採原字串碼位，含起點不含終點。框的量尺見各幅 width 與 height。

[圖形符號表](glyph-key.tsv) 按欄列弧、圈、菱、三角與方形等記號。初錄的十個 □ 和覆核版的十個 ▫ 皆對應印刷空方，非缺字。○ 也可能是分段圈。這些代用符號只記形狀。另見[圖區與印記](marks.tsv)。第 020 幅左題「手少陰三焦經」照刻保留。

画像022の右側の図説は時計回りに、左側は反時計回りに九十度回してご覧ください。通読版では、刊記を撮り直した画像035を省いています。

Read the two postscripts from 029L to 031R, then the catalogue from 031L. The reading edition omits a second photograph of the final nine columns. The location file gives estimated rectangles and clockwise rotations. An empty square is a printed symbol in all ten instances. Open circles can also mark sections. The initial transcription misses a short heading at 028R10, restored in the reviewed edition.

To locate a column, join the two region tables on frame, side and observed_index. Marginal regions do not add to the column count. The PDF links each page to the source image and the continuous text places one column on each line.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 1531 段欄內成對的〔 〕，包括小標題、夾注及小字。小字與旁注保留原錄。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- This index covers paired brackets within a column, including short headings and annotations. Glosses and side notes retain their original readings. The offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標欄內成對的〔 〕、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 41 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 41 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300054929-shinkyu-shisho/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。按攝影幅、半葉和文字區記錄讀序。分別處理橫題、直欄及轉向圖說，保存可辨片假名、圈點與夾註。透字與藏印不混入正文。圖像本身不收錄。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The transcription follows image frames, page sides and text areas. Horizontal headings, vertical columns and rotated captions are distinguished. Legible katakana, punctuation and small notes are retained. Show-through and ownership stamps are distinguished from the text. Images are not redistributed.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館，DIG-CBUL-10538，函號 73193。國書作者欄作今村了庵。第 003 幅右面見返與左面序文分錄。此件限該館此一藏本，未用同題他本補字。僅供歷史研究。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-10538, shelf number 73193. The NIJL catalogue lists 今村了庵. The title panel and preface on frame 003 are recorded separately. Only this copy was transcribed. For historical research only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《鍼灸指掌》（今邨了菴著，元治元年，敬業館藏版，千葉大學附屬圖書館亥鼻分館，國書 300054929） / Shinkyū shishō — Illustrated Acupuncture and Moxibustion in Edo Japan (Imamura Ryōan, 1864, Chiba 73193)*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300054929-shinkyu-shisho/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054929-shinkyu-shisho/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
