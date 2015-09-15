Ruby実装でとりあえずやっておけることとしてこれがある。ただしSinatraはかなり直感的に書けるようになっているので結構色々補わないといけない。そのためのメモ。

おおよそrackアプリについてのわかりやすい解説
http://qiita.com/higuma/items/838f4f58bc4a0645950a

ルーティングについて
=

素の
```.rb
  def call(env)
    [ 200,                                          # ステータス(Integer)
      { 'Content-Type' => 'text/plain' },           # レスポンスヘッダ(Hash)
      env.keys.sort.map {|k| "#{k} = #{env[k]}\n" } # body(StringのArray)
    ]
  end
```
だとルーティングもへったくれもなくて、すべてのリクエストはこのメソッドが受けることになっている。リクエストによる情報はこのenv引数(ハッシュ)に入っている。
主に使いそうな要素(すべての要素は上記のqiitaエントリ参照)

```
HTTP_CONNECTION = keep-alive
HTTP_HOST = localhost:9292
HTTP_VERSION = HTTP/1.1
PATH_INFO = /hogehoge
QUERY_STRING = 
REMOTE_ADDR = 127.0.0.1
REMOTE_HOST = localhost
REQUEST_METHOD = GET
REQUEST_PATH = /hogehoge
REQUEST_URI = http://localhost:9292/hogehoge
SCRIPT_NAME = 
SERVER_NAME = localhost
SERVER_PORT = 9292
SERVER_PROTOCOL = HTTP/1.1
```
このREQUEST_METHOD、RERQUEST_PATHあたりを利用して自前でルーティングする。

ex:

```.rb
    def call
      case @env['REQUEST_METHOD']
      when 'GET'
        case @env['PATH_INFO']
        when "/"; action_index
        when "/mypage"; action_mypage
        when "/report"; action_report
        else; not_found
        end

      when 'POST'
        case @env['PATH_INFO']
        when '/login'; action_login
        else; not_found
        end

      else
        not_found
      end

      @body = [@body] unless @body.respond_to?(:each)
      response
    end
```

レスポンスについて
=

RackAppのcallメソッドの帰り値は以下のような配列になっている
```
[
  status_code, #基本的には200とかだと思う　リダイレクトなら302,3になるんかね。まだよくわかってないけど
  response_header, # ハッシュ。そのまま。
  response_body # 以下の仕様
]
```

 - 文字列配列。なぜ配列なのかわからん
 - to_pathメソッドを持つオブジェクト（ファイルを返す）
  - [るりまサーチ](http://docs.ruby-lang.org/ja/search/class:File/query:to_path/)。要はFileオブジェクトの認識でいいのかな
 - ストリームオブジェクト(あんまりちゃんとわかってない)

現実的にはerbのrender結果を渡すことになるんだろうと思われる。ISUCON4模範解答のsora_h先生だとこんな感じにやっている。

```.rb
      def render(template, layout = :base)
        @headers['Content-Type'] ||= 'text/html'
        @status ||= 200
        @body = [erb(template, layout)]
      end

      def erb(name, layout = :base)
        if layout
          erb(layout, nil) { erb(name, nil) }
        else
          App.view(name).result(binding)
        end
      end

#↓は↑のApp.view   
  def self.view(name)
      @views ||= {}
      @views[name] ||= begin
        Erubis::FastEruby.new(File.read(File.join(VIEWS_DIR, "#{name}.erb")))
      end
    end
```
これはerbをerubisでレンダリングしているから評価部分はこうなっている。実際はHamlとかかもしれないから各シンタックスのレンダラーくらいは網羅しときたい。と思ったらわかりやすいエントリがあった。感謝。
http://qiita.com/umanoda/items/a9ac062c69142ef63863

famlやらなんやらもコレになってると思いたい。後で確かめてみる。syntaxとしてはerubis(erb),slim,faml,Hamlit(haml)がのどれかであるとは思うのでこのあたりを抑えればいいだろう。

sessionとかについて
=
これは`sinatra/base`でもどっちみち

```.rb
use Rack::Session::Cookie, secret: 'hogehoge'
```
ってやってるからほとんど変わらない？  
flashについても同様。(そもそも模範解答だと使ってないけど）  
一応リポジトリ貼っとく。  
https://github.com/nakajima/rack-flash  
http://www.rubydoc.info/github/rack/rack/Rack/Session/Cookie  

この辺の知識でいけるかなあ。

以上を踏まえたテンプレ
=
TODO

 - プロファイリングについて
StackProfがいいのかなあ（これも去年の模範解答からのアレだけど）
適当にrack-midlleware挟むだけでよろしくやってくれてる感じはあるけど。調べる。（こうほ:ruby-prof, rack-lineprof)
 - Unicorn代替
https://github.com/kazeburo/rhebok がはやいとか。枯れてないのでコワイ気もするが、とりあえず上げておく。