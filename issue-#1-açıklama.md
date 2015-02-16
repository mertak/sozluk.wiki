gerekli işlem `routes.rb` içerisinde [buradaki](http://stackoverflow.com/questions/22891052/how-to-change-a-route-name-rails-4) uygulanması ile çözülebilir. 

```ruby
resources :posts, :path => 'blogs', :as => 'blogs' do
  resources :writers 
end
```

ilgili kod kümesi [sozlük](https://github.com/mertak/sozluk) için uyarlanabilir. 