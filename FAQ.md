* How can I install and use it?
  * At the moment the project is experimental, and very much work in progress. As soon as possible I'll provide an installation script, ubuntu packages, and possibly ready to go raspberry pi images

* Does it support autoguiding?
  * Not yet. Ideally, I would like to reuse as much code as possible, so I don't have to reinvent the wheel, and write yet another autoguiding engine. This means some other autoguiding application should provide a backend service, and control APIs. The best candidate so far is OpenPHD2, as they already provide APIs, however there's no backend daemon at the moment. You can vote/comment on this PR to request the change to PHD developers: https://github.com/OpenPHDGuiding/phd2/issues/683

* Is there a mobile or tablet version?
  * Not yet, but you shouldn't have any issues running it on a mobile browser (though of course it will not be as optimized as a native app can be). There are long term plans for a mobile version using React Native, but first I'd like to have a more feature complete web version.