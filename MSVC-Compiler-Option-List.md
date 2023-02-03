#========== Windows MSVC(cl.exe) コンパイラオプション ==========  
## 最適化  
/O1               コードを最小化する  
/O2               コードを最速化する  
/Ob<n>            インライン展開 (既定値 n=0)  
/Od               最適化を無効にする (既定)  
/Og               グローバルな最適化を有効にする (非推奨)  
/Oi[-]            組み込み関数を有効にする  
/Os               実行可能ファイルで、サイズの小ささを優先する  
/Ot               実行可能ファイルで、実行速度を優先する  
/Ox               /GFまたは/gfを含まない/O2のサブセット  
/Oy[-]            フレーム ポインタの省略を有効にする(x86のみ)  
/favor            指定したアーキテクチャまたは、一連のアーキテクチャ用に最適化されたコードを生成する  

## コード生成  
/arch:{  
  {IA32|SSE|SSE2|AVX|AVX2} (x86で指定できる)  
  {AVX|AVX2|AVX512}        (x64で指定できる)  
  {ARMv7VE|VFPv4}          (ARMで指定できる)  
}  
・各アーキテクチャでの命令の種類  
| `Option` | `Content` |
| :-- | :-- |
| /arch:IA32 | 拡張命令なし |
| /arch:SSE | ストリーミング SIMD 拡張命令 (SSE) |
| /arch:SSE2 | ストリーミング SIMD 拡張命令 2 (SSE2) (規定) |
| /arch:AVX | Advanced Vector Extensions (AVX) |
| /arch:AVX2 | Advanced Vector Extensions 2 命令(AVX2) |
| /arch:AVX512 | Intel Advanced Vector Extensions 512 命令 |
| /arch:ARMv7VE | ARMv7VE 仮想化拡張命令 |
| /arch:VFPv4 | ARM VFPv4 命令 (ARMの場合、デフォルト命令はVFPv3) |

## 共通言語ランタイム(CLS)
/clr[:オプション]で1つ以上のオプションを選択  
  :なし  
  :NetCore  
  :nostdlib  
  :pure                 非推奨(visual studio 2017以降で削除)  
  :safe                 非推奨(visual studio 2017以降で削除)  
  :noAssembly           非推奨  
  :initialAppDomain 

## 例外処理モデルの構成  
/EH[a|s|c|r][-]例外処理モデルのサポートを決定する. a,s,c,rから複数選択可能
| Mode | Content |
| :--  | :--     |
| a | *標準 C++ スタックアンワインドを有効にします.  構文を使用するときに、構造化された (非同期) 例外と標準 C++ (同期) 例外の両方をキャッチし catch(...) ます. /EHa****/EHs 引数と引数の両方をオーバーライドし /EHc ます. |
| s | *標準 C++ スタックアンワインドを有効にします. 構文を使用する場合は、標準 C++ 例外のみをキャッチcatch(...)します. /EHcが指定されていない場合、コンパイラは** extern "C"**として宣言された関数がthrow C++ 例外であると見なします. |
| c | */EHsと共に使用する場合, コンパイラは** extern "c"** として宣言された関数がC++ 例外ではないと見なしthrowします. |
| r | *コンパイラに、すべてのnoexcept関数のランタイム終了チェックを生成するように指示する. デフォルトでは、noexceptのランタイムチェックは、関数が非throw関数のみを呼び出すとコンパイラーが判断した場合に最適化される可能性があります. このオプションは、いくつかの追加コードを犠牲にして、厳密なC ++準拠を提供します. /EHsまたは/EHaが指定されていない場合、/EHrは無視されます. |
| - | *前のオプション引数をクリア. たとえば、/ EHsc-は/ EHs / EHc-として解釈され、/ EHsと同等. |

## 浮動小数点の動作を指定
/fp:[precise | strict | fast | except[-]]  
| Mode | Content |
| :-- | :-- |
| /GA | Windowsアプリケーション用に最適化 |
| /Gd | __cdecl呼び出し規約を使用(x86のみ) |
| /Gr | __fastcall呼び出し規約を使用(x86のみ) |
| /Gv | __vectorcall呼び出し規約を使用(x86,x64) |
| /Gz | __stdcall呼び出し規約を使用(x86のみ) |
| /Ge | スタックプローブの有効化(非推奨) |
| /GF | 文字列プールを有効(同一文字列の削除) |
| /Gh | フック関数_penter()を呼び出す |
| /GH | フック関数_pexit()を呼び出す |
| /GL[-] | プログラム全体の最適化を有効にする. /GL-で明示的に無効にする. (デフォルトで無効) |
