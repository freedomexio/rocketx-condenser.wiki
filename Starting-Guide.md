# Guide to editing RocketX Condenser

You will need to make these required changes for your website.


***


## App configuration file: src/app/client_config.json

* export const APP_NAME = 'RocketX';

* export const APP_NAME_LATIN = 'RocketX';

* export const APP_NAME_UPPERCASE = 'ROCKETX';

* export const APP_ICON = 'rocketx';

* export const APP_URL = 'https://www.rocketx.com';

* export const APP_DOMAIN = 'www.rocketx.com';

* export const SCOT_TAG = 'rocketx';

* export const TAG_LIST = List(['rocketx', 'rox', 'rockx', 'rocks']);

* export const LIQUID_TOKEN = 'Rox';

* export const LIQUID_TOKEN_UPPERCASE = 'ROX';

* export const SCOT_DENOM = 100000000;

* export const DEFAULT_LANGUAGE = 'en'; 

* export const TWITTER_HANDLE = '@rocketx';

* export const SHARE_IMAGE = 'https://' + APP_DOMAIN + '/images/steemit-share.png'; 
    * You can find and replace here: scr/app/assets/images

* export const TWITTER_SHARE_IMAGE = 'https://' + APP_DOMAIN + '/images/steemit-twshare.png';
    * You can find and replace here: scr/app/assets/images

* export const SITE_DESCRIPTION =
    * 'Rocketx is a social media platform where everyone gets paid for ' +
    * 'creating and curating content. It leverages a robust digital points system, called ROX, that ' +
    * 'supports real value for digital rewards through market price discovery and liquidity';
