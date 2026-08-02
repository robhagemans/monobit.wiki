KanjiTalk, the Japanese-language version of classic MacOS, stored its Kanji bitmap fonts in `fbit` resources. This resource format is entirely different from the `FONT`/`NFNT` bitmap resources used for Western scripts, and from the later `sbit` format.

There is very limited information available on the internet on this format, so I have reverse-engineered it.

Available information
=====================

The only known source is a passing reference in the [Apple Japan TechNote 10004](http://mirror.informatimago.com/next/developer.apple.com/ja/technotes/tn10004.html). The relevant passage in this document is:

> 漢字Talkでは、日本語ビットマップフォントのビットマップデータを'fbit'というリソースで持ち、'fdef'というコードリソースによりそのビットマップデータにアクセスします。この'fbit'リソースのヘッダにはその'fbit'フォントと結びつけられた'FOND'リソースのリソースIDを定義するフィールドが存在します。fbitの標準ヘッダフォーマットは以下の通りです。

```
type 'fbit'{
   unsigned hex integer	/*フォントフラグ*/
   literal longInt		/*リソースタイプ*/
   unsigned integer	/*リソースIDナンバー*/
   unsigned integer	/*バージョンナンバー*/
   unsigned integer	/*fdefIDナンバー*/
   fill long		/*fdefコードへのポインタ*/
   unsigned integer	/*FOND ID*/
   unsigned integer	/*プライオリティー*/
   fill long		/*予備*/
   unsigned integer	/*文字の高さ*/
   unsigned integer	/*文字の横幅*/
   unsigned hex integer	/*フォントのスタイル*/
   unsigned integer	/*将来のために予約*/
   unsigned hex integer	/*このフォントの最初の漢字コード*/
   unsigned hex integer	/*このフォントの最後の漢字コード*/
};
```

> 漢字Talk7.1では「旧FEP・丸漢サポート」が、システムのブート時に上記のfbitヘッダをエントリフォーマットとするfbitヘッダテーブルをシステムヒープに作成し、fdefコードへのポインタをセットします。日本語のビットマップフォントを表示するときには、「旧FEP・丸漢サポート」は指定されたフォントサイズとfont family IDのフォントをfbitヘッダテーブルから探しだしfdefルーチンを通してそのビットマップデータを得ます。

This translates to:

> In KanjiTalk, the bitmap data for Japanese bitmap fonts is held in a resource called fbit, and access to that bitmap data is done through a code resource called fdef. The header of this fbit resource contains a field defining the resource ID of the FOND resource that is linked to that fbit font. The standard header format for fbit is as follows:

```
type 'fbit' {
    unsigned hex integer   /* font flags */
    literal longInt        /* resource type */
    unsigned integer       /* resource ID number */
    unsigned integer       /* version number */
    unsigned integer       /* fdef ID number */
    fill long              /* pointer to fdef code */
    unsigned integer       /* FOND ID */
    unsigned integer       /* priority */
    fill long              /* reserved */
    unsigned integer       /* character height */
    unsigned integer       /* character width */
    unsigned hex integer   /* font style */
    unsigned integer       /* reserved for future use */
    unsigned hex integer   /* first kanji code in this font */
    unsigned hex integer   /* last kanji code in this font */
};
```

> In KanjiTalk 7.1, the "旧FEP・丸漢サポート" ("Legacy FEP / Marukan Support") extension creates an fbit header table in the system heap at boot time, and sets the pointer to the fdef code. When displaying a Japanese bitmap font, the Legacy FEP / Marukan Support extension searches the fbit header table for the font matching the specified font size and font family ID, and obtains the bitmap data through the fdef routine.


Reverse-engineering notes
=========================

## Resource fork format

`fbit` resources reside in resource forks, in the same way as `NFNT` and other resources. 

~A difference with the standard resource fork format is that the resource fork headers do not contain a name table in the same way. The names of the fonts appear to be stored in the 240-byte reserved area in the resource fork header. There's a `uint8` string length at byte 0x30, followed by the file name as a string in mac-roman or mac-japanese encoding.~ This is likely done by software that handles the file, such as StuffIt archiver; it's not a dependable part of a resource fork. See https://retrocomputing.stackexchange.com/questions/30343/what-is-stored-in-the-0x0010-to-0x0100-offset-range-of-classic-mac-resource-fork/30351#30351

## `fdef` resources

The resource fork may contain `fdef` resources. The documentation suggests that these contain code that finds the glyph definition for a code point. This would be very difficult to parse, but fortunately I have so far not needed this information as the encoding is (also?) stored in the `fbit` resource.

## `fbit` resources

The header of the `fbit` resource itself is as above. The key fields are the glyph width and height, and the first and last code point.

The header is followed by an encoding runs table, which maps the storage order to (a version of) Shift-JIS. After that follow the glyph definitions.

I have so far found three different storage models, where the difference is in how the encoding information is stored. They are most easily distinguished by the value of the header's `fdef` ID field

### `fdef` ID 0
In this model, the encoding table follows the header immediately and is itself immediately followed by the glyph bitmaps.

### `fdef` ID 5
The header is followed by a gap of 78 bytes (the first `uint16` is 128 or 256; otherwise zeroed), followed by the encoding table. The glyph definitions are stored sequentially in the data fork, raw without header.

### `fdef` ID 7
The header is followed by a gap of 16 bytes (`uint16`s 0, 8, 256, 0, 1024; otherwise zeroed) followed by a uint32 pointer into the data fork, followed by a gap of 44 zeroed bytes, followed by the encoding table. The glyph definitions are stored in the data fork at the position given by the pointer, as a byte offset from the start of the file. 

### Encoding table
The encoding table starts with a `uint16` length field, denoting the number of records to follow. Each record is:
```
uint16 first
uint16 last
uint16 count
```
These fields indicate the codepoints for the characters stored, _by ordinal value in the Shift-JIS table_. In other words, codepoint 0x81 40 has ordinal 0, codepoint 0x82 40 has ordinal 188. Note that the valid ranges for the second byte are 0x40 -- 0x7e, 0x80 -- 0xfc (both inclusive).

### Glyph bitmaps
The glyph bitmaps are fairly straightforward: row-major, big-endian, and bit-aligned. So, for 12-pixel wide glyphs, the first byte holds the leftmost 8 pixels of the top row, with the most-significant bit used for the leftmost pixel. The second byte holds the rightmost 4 pixels of the first row and the leftmost 4 pixels of the second row, the third byte holds the rightmost 8 pixels of the second row, and so on.










