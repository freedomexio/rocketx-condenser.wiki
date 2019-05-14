# Guide to editing RocketX Condenser

You will need to make these required changes for your website.


***


**App configuration file: src/app/client-config.json**

* export const APP_NAME = 'RocketX';

* export const APP_NAME_LATIN = 'RocketX';

* export const APP_NAME_UPPERCASE = 'ROCKETX';

* export const APP_ICON = 'rocketx';

* export const APP_URL = 'https://www.weedcash.network';

* export const APP_DOMAIN = 'www.weedcash.network';

* export const SCOT_TAG = 'rocketx';

* export const TAG_LIST = List(['rocketx', 'rox', 'rockx', 'rocks']);

* export const LIQUID_TOKEN = 'Rox';

* export const LIQUID_TOKEN_UPPERCASE = 'ROX';

* export const DEFAULT_LANGUAGE = 'en'; 

* export const TWITTER_HANDLE = '@rocketx';

* export const SHARE_IMAGE = 'https://' + APP_DOMAIN + '/images/steemit-share.png'; 
    * You can find and replace here: scr/app/assets/images

* export const TWITTER_SHARE_IMAGE = 'https://' + APP_DOMAIN + '/images/steemit-twshare.png';
    * You can find and replace here: scr/app/assets/images

* export const SITE_DESCRIPTION =
    * 'Weedcash is a social media platform where everyone gets paid for ' +
    * 'creating and curating content. It leverages a robust digital points system, called WEED, that ' +
    * 'supports real value for digital rewards through market price discovery and liquidity';
