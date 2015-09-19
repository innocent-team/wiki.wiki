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

 - 素rack appテンプレート(去年のsorahの模範解答のパクリです)

```.rb
require 'digest/sha2'
require 'rack/utils'
require 'rack/request'
require 'erubis'

module Isucon4
  class App

    VIEWS_DIR = "#{__dir__}/views"
    LAYOUT_REPLACER = '<%= yield %>'

    def self.view(name)
      @views ||= {}
      @views[name] ||= begin
        path = File.join(VIEWS_DIR, "#{name}.erb")
        Erubis::FastEruby.new(File.read(path)).tap do |erb|
          erb.filename = path
        end
      end
    end

    def self.layout(name)
      @layouts ||= {}
      e = @layouts[name]
      return e if e

      body = layout_(name) { LAYOUT_REPLACER }.split(LAYOUT_REPLACER).each(&:freeze)
      @layouts[name] = body
    end

    def self.layout_(name)
      view(name).result(binding)
    end

    def self.call(env)
      self.new(env).call
    end

    def initialize(env)
      @env = env
      @status = nil
      @headers = {}
      @body = []
    end

    module ResponseMethods
      def response
        [@status || 200, @headers, @body]
      end

      def content_type(type)
        @headers['Content-Type'] = type
      end

      def render(template, layout = :base)
        @headers['Content-Type'] ||= 'text/html'
        @status ||= 200
        @body = erb(template, layout)
      end

      def erb(name, layout = :base)
        if layout
          l = App.layout(layout)
          [l[0], erb(name, nil)[0], l[1]]
        else
          [App.view(name).result(binding)]
        end
      end

      def not_found
        @status = 404
        @headers = {'Content-Type' => 'text/plain'}
        @body = ['not found']
      end

      def redirect(path)
        @status = 302
        @headers['Location'.freeze] = path
      end
    end

    module Helpers
      def request
        @request ||= Rack::Request.new(@env)
      end

      def request_ip
        @env['HTTP_X_FORWARDED_FOR'] || @env['REMOTE_ADDR']
      end

      def cookies
        @cookies ||= @env['HTTP_COOKIE'] ? @env['HTTP_COOKIE'].split(/;\s*/).map{|_| _.split('='.freeze,2) }.to_h : {}
      end

      def cookie_set(key, value)
        (@headers['Set-Cookie'] ||= '') << "#{key}=#{value};path=/\n"
      end

      def cookie_rem(key)
        (@headers['Set-Cookie'] ||= '') << "#{key}=;path=/;max-age=0\n"
      end

      def params
        @params ||= request.params
      end

      def calculate_password_hash(password, salt)
        Digest::SHA256.hexdigest "#{password}:#{salt}"
      end
    end

    module Actions
      def action_index
        content_type 'text/html'
        n = cookies['notice'.freeze]
        cookie_rem 'notice'.freeze if n
        @body = INDEX_VIEWS[n.to_i]
      end

      def action_login
        user, err = attempt_login(params['login'], params['password'])
        if user
          cookie_set 'login'.freeze, user['login']
          redirect '/mypage'.freeze
        else
          cookie_set 'notice'.freeze, err
          redirect '/'.freeze
        end
      end

      def action_mypage
        unless current_user
          cookie_set 'notice'.freeze, INDEX_MUST_LOGGED_IN
          return redirect '/'
        end

        @body = [
          '<!DOCTYPE html><html><head><meta charset="UTF-8"><link rel="stylesheet" href="/stylesheets/bootstrap.min.css"><link rel="stylesheet" href="/stylesheets/bootflat.min.css"><link rel="stylesheet" href="/stylesheets/isucon-bank.css"><title>isucon4</title></head><body><div class="container"><h1 id="topbar"><a href="/"><img src="/images/isucon-bank.png" alt="いすこん銀行 オンラインバンキングサービス"></a></h1><div class="alert alert-success" role="alert">ログインに成功しました。<br>未読のお知らせが０件、残っています。</div><dl class="dl-horizontal"><dt>前回ログイン</dt><dd id="last-logined-at">'.freeze,
          Time.at(last_login['at'].to_i).strftime("%Y-%m-%d %H:%M:%S"),
          '</dd><dt>最終ログインIPアドレス</dt><dd id="last-logined-ip">'.freeze,
          last_login['ip'],
          '</dd></dl><div class="panel panel-default"><div class="panel-heading">お客様ご契約ID：'.freeze,
          current_user['login'],
          '様の代表口座</div><div class="panel-body"><div class="row"><div class="col-sm-4">普通預金<br><small>東京支店　1111111111</small><br></div><div class="col-sm-4"><p id="zandaka" class="text-right">―――円</p></div><div class="col-sm-4"><p><a class="btn btn-success btn-block">入出金明細を表示</a><a class="btn btn-default btn-block">振込・振替はこちらから</a></p></div><div class="col-sm-12"><a class="btn btn-link btn-block">定期預金・住宅ローンのお申込みはこちら</a></div></div></div></div></div></body></html>'.freeze
        ]
      end

      def action_report
        redis.save
        content_type 'application/json'
        @body = [{
          banned_ips: banned_ips,
          locked_users: locked_users,
        }.to_json]
      end
    end

    include ResponseMethods
    include Helpers
    include Actions

    def call
      meth = @env['REQUEST_METHOD'.freeze]
      path = @env['PATH_INFO'.freeze]

      case
      when path == '/login'.freeze
        action_login
      when meth == 'GET'.freeze
        case path
        when '/'.freeze
          action_index
        when '/mypage'.freeze
          action_mypage
        when '/report'.freeze
          action_report
        else
          not_found
        end
      else
        not_found
      end

      response
    end
  end
end
```

雰囲気を感じろ