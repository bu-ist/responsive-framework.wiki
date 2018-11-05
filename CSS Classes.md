# CSS Classes

Because we updated our coding standards to better match WordPress's,
many CSS classes changed from 1.0 to 2.0. A number of new classes
have also been added to help with specificity issues.

## The general rule

Wherever we used to `camelCase-and-hyphenateWords`, we now simply
`hyphenate-and-thats-it`.

## CSS Classes

### Changed

| Responsive 1.x | Responsive 2.x | Status |
| ------------- | ------------- | -----------|
| `.sidebarLocation-left` | `.sidebar-location-left`  | Changed |
| `.sidebarLocation-right` | `.sidebar-location-right`  | Changed |
| `.sidebarLocation-bottom` | `.sidebar-location-bottom` | Changed |
| `.sidebarPosts` | `.sidebar-posts` | Changed |
| `.sidebarProfiles` | `.sidebar-profiles` | Changed |
| `.siteFooter` | `.site-footer` | Changed |
| `.siteFooter-info` | `.site-footer-info` | Changed |
| `.siteFooter-social` | `.site-footer-social` | Changed |
| `.primaryNav` | `.primary-nav` | Changed |
| `.primaryNav-menu` | `.primary-nav-menu` | Changed |
| `.navToggle` | `.nav-toggle` | Changed |
| `.archiveLink` | `.archive-link` | Changed |
| `.widgetTitle` | `.widget-title` | Changed |
| `.bannerContainer` | `.banner-container` | Changed |
| `.bannerContainer-windowWidth` | `.banner-container-window-width` | Changed |
| `.bannerContainer-pageWidth` | `.banner-container-page-width` | Changed |
| `.bannerContainer-contentWidth` | `.banner-container-content-width` | Changed |
| `.searchToggle` | `.search-toggle` | Changed |
| `.utilityNav` | `.utility-nav` | Changed |
| `.l-sideNav` | `.l-side-nav` | Changed |
| `.l-noNav` | `.l-no-nav` | Changed |
| `.l-topNav` | `.l-top-nav` | Changed |
| `.backLink` | `.back-link` | Changed |
| `.singleEvent` | `.single-event` | Changed |
| `.responsiveVideo` | `.responsive-video` | Changed |
| `.calendar-topic` | `.calendar-topics` | Changed |
| `.advanced` | `.profile-item-advanced` | Changed |
| `.mini` | `.profile-item-mini` | Changed |
| `.default` | `.profile-item-default` | Changed |
| `.basic` | `.profile-item-basic` | Changed |
| `article[role=main]` | `.content-area` | Changed |

### Removed

| Responsive 1.x | Responsive 2.x | Status |
| ------------- | ------------- | -----------|
| `.post-title` |  | Removed |
| `.has-info-links` |  | Removed |
| `.has-info-links-social` |  | Removed |
| `.has-info-social` |  | Removed |
| `.has-links-social` |  | Removed |
| `.has-info` |  | Removed |
| `.has-links` |  | Removed |
| `.has-social` |  | Removed |
| `.site-footer-brand` |  | Removed |
| `.dateSummary` |  | Removed |
| `.profile-info` |  | Removed |
| `.fn` |  | Removed |
| `.headline` |  | Removed |
| `.excerpt` |  | Removed |
| `.thumb` |  | Removed |
| `.published` |  | Removed |
| `.default` |  | Removed |
| `.date` |  | Removed |
| `.graphic` |  | Removed |
| `.full-date` |  | Removed |
| `.day` |  | Removed |
| `.monthCalendar` |  | Removed |
| `.news-posts` |  | Removed |
| `.tags` |  | Removed |
| `.byline` |  | Removed |
| `.calendar-range` |  | Removed |
| `.event-list` |  | Removed |
| `.event-date` |  | Removed |
| `.event-link` |  | Removed |
| `.description` |  | Removed |
| `.additionalDetails` |  | Removed |
| `.profile-thumb` |  | Removed |
| `.basic` |  | Removed |
| `.name` |  | Removed |
| `.email` |  | Removed |
| `.summary` |  | Removed |

### Added

| Responsive 1.x | Responsive 2.x | Status |
| ------------- | ------------- | -----------|
|  | `.content-container-narrow`  | Added |
|  | `.post-part` | Added |
|  | `.post-headline` | Added |
|  | `.post-meta` | Added |
|  | `.post-thumb` | Added |
|  | `.gallery-item` | Added |
|  | `.gallery-icon` | Added |
|  | `.gallery-caption` | Added |
|  | `.col-remove` | Added |
|  | `.col-margin-remove` | Added |
|  | `.col-push-remove` | Added |
|  | `.col-pull-remove` | Added |
|  | `.col-offset-remove` | Added |
|  | `.col-xs-remove` | Added |
|  | `.col-xs-margin-remove` | Added |
|  | `.col-xs-push-remove` | Added |
|  | `.col-xs-pull-remove` | Added |
|  | `.col-xs-offset-remove` | Added |
|  | `.col-sm-remove` | Added |
|  | `.col-sm-margin-remove` | Added |
|  | `.col-sm-push-remove` | Added |
|  | `.col-sm-pull-remove` | Added |
|  | `.col-sm-offset-remove` | Added |
|  | `.col-md-remove` | Added |
|  | `.col-md-margin-remove` | Added |
|  | `.col-md-push-remove` | Added |
|  | `.col-md-pull-remove` | Added |
|  | `.col-md-offset-remove` | Added |
|  | `.col-lg-remove` | Added |
|  | `.col-lg-margin-remove` | Added |
|  | `.col-lg-push-remove` | Added |
|  | `.col-lg-pull-remove` | Added |
|  | `.col-lg-offset-remove` | Added |
|  | `.widget-post-meta` | Added |
|  | `.widget-calendar-picker` | Added |
|  | `.widget-post-headline` | Added |
|  | `.widget_links` | Added |
|  | `.widget_archive` | Added |
|  | `.widget-calendar-event` | Added |
|  | `.widget-calendar-event-default` | Added |
|  | `.widget-calendar-link` | Added |
|  | `.widget-calendar-link-graphic` | Added |
|  | `.widget-calendar-date` | Added |
|  | `.widget-calendar-date-default` | Added |
|  | `.widget-calendar-date-graphic` | Added |
|  | `.widget-calendar-title-default` | Added |
|  | `.widget-calendar-title-graphic` | Added |
|  | `.widget-calendar-day-graphic` | Added |
|  | `.widget-calendar-month-graphic` | Added |
|  | `.widgetnav` | Added |
|  | `.widget_categories` | Added |
|  | `.widget-post-excerpt` | Added |
|  | `.widget-post-thumbnail` | Added |
|  | `.widget-post-thumbnail-title-date` | Added |
|  | `.single-meta` | Added |
|  | `.single-meta-info` | Added |
|  | `.single-meta-post-title` | Added |
|  | `.single-meta-byline` | Added |
|  | `.single-event-schedule` | Added |
|  | `.single-event-schedule-list` | Added |
|  | `.single-event-schedule-start` | Added |
|  | `.single-event-schedule-end` | Added |
|  | `.single-event-schedule-allday` | Added |
|  | `.single-event-label` | Added |
|  | `.single-event-speakers-label` | Added |
|  | `.single-event-audience-label` | Added |
|  | `.single-event-departments-label` | Added |
|  | `.single-event-location-label` | Added |
|  | `.single-event-location-building-label` | Added |
|  | `.single-event-location-room-label` | Added |
|  | `.single-event-fees-label` | Added |
|  | `.single-event-fee-label` | Added |
|  | `.single-event-fee-general-label` | Added |
|  | `.single-event-fee-public-label` | Added |
|  | `.single-event-fee-staff-label` | Added |
|  | `.single-event-fee-student-label` | Added |
|  | `.single-event-fee-bu-student-label` | Added |
|  | `.single-event-fee-senior-label` | Added |
|  | `.single-event-deadline-label` | Added |
|  | `.single-event-registration-label` | Added |
|  | `.single-event-contact-org-label` | Added |
|  | `.single-event-contact-name-label` | Added |
|  | `.single-event-contact-email-label` | Added |
|  | `.single-event-contact-phone-label` | Added |
|  | `.single-event-time` | Added |
|  | `.single-event-description` | Added |
|  | `.single-event-additional-details` | Added |
|  | `.single-event-speakers-info` | Added |
|  | `.single-event-audience-info` | Added |
|  | `.single-event-departments-info` | Added |
|  | `.single-event-location-info` | Added |
|  | `.single-event-location-building-info` | Added |
|  | `.single-event-location-room-info` | Added |
|  | `.single-event-fees-info` | Added |
|  | `.single-event-fee-info` | Added |
|  | `.single-event-fee-general-info` | Added |
|  | `.single-event-fee-public-info` | Added |
|  | `.single-event-fee-staff-info` | Added |
|  | `.single-event-fee-student-info` | Added |
|  | `.single-event-fee-bu-student-info` | Added |
|  | `.single-event-fee-senior-info` | Added |
|  | `.single-event-deadline-info` | Added |
|  | `.single-event-registration-info` | Added |
|  | `.single-event-contact-org-info` | Added |
|  | `.single-event-contact-name-info` | Added |
|  | `.single-event-contact-email-info` | Added |
|  | `.single-event-contact-phone-info` | Added |
|  | `.profile-name-mini` | Added |
|  | `.cf-course-title` | Added |
|  | `.cf-course-id` | Added |
|  | `.cf-course-id-color` | Added |
|  | `.cf-course-info` | Added |
|  | `.cf-course-offered` | Added |
|  | `.cf-course-prereqs` | Added |
|  | `.cf-course-card` | Added |
|  | `.icon-dropbox` | Added |
|  | `.icon-dropbox-alt` | Added |
|  | `.icon-facebook` | Added |
|  | `.icon-facebook-alt` | Added |
|  | `.icon-flickr` | Added |
|  | `.icon-flickr-alt` | Added |
|  | `.icon-foursquare` | Added |
|  | `.icon-foursquare-alt` | Added |
|  | `.icon-github` | Added |
|  | `.icon-github-alt` | Added |
|  | `.icon-googleplus` | Added |
|  | `.icon-googleplus-alt` | Added |
|  | `.icon-instagram` | Added |
|  | `.icon-instagram-alt` | Added |
|  | `.icon-kickstarter` | Added |
|  | `.icon-kickstarter-alt` | Added |
|  | `.icon-linkedin` | Added |
|  | `.icon-linkedin-alt` | Added |
|  | `.icon-paypal` | Added |
|  | `.icon-paypal-alt` | Added |
|  | `.icon-pinterest` | Added |
|  | `.icon-pinterest-alt` | Added |
|  | `.icon-pocket` | Added |
|  | `.icon-pocket-alt` | Added |
|  | `.icon-reddit` | Added |
|  | `.icon-reddit-alt` | Added |
|  | `.icon-renren` | Added |
|  | `.icon-retweet` | Added |
|  | `.icon-snapchat` | Added |
|  | `.icon-snapchat-alt` | Added |
|  | `.icon-soundcloud` | Added |
|  | `.icon-soundcloud-alt` | Added |
|  | `.icon-spotify` | Added |
|  | `.icon-stackexchange` | Added |
|  | `.icon-stackexchange-alt` | Added |
|  | `.icon-stackoverflow` | Added |
|  | `.icon-stackoverflow-alt` | Added |
|  | `.icon-stumbleupon` | Added |
|  | `.icon-stumbleupon-alt` | Added |
|  | `.icon-twitter` | Added |
|  | `.icon-twitter-alt` | Added |
|  | `.icon-tumblr` | Added |
|  | `.icon-tumblr-alt` | Added |
|  | `.icon-vimeo` | Added |
|  | `.icon-vimeo-alt` | Added |
|  | `.icon-vine` | Added |
|  | `.icon-vine-alt` | Added |
|  | `.icon-weibo` | Added |
|  | `.icon-weibo-alt` | Added |
|  | `.icon-wordpress` | Added |
|  | `.icon-youtube` | Added |
|  | `.icon-youtube-alt` | Added |
|  | `.icon-action` | Added |
|  | `.icon-ban` | Added |
|  | `.icon-bookmark` | Added |
|  | `.icon-close` | Added |
|  | `.icon-delete` | Added |
|  | `.icon-download` | Added |
|  | `.icon-downloadbox` | Added |
|  | `.icon-like` | Added |
|  | `.icon-like-alt` | Added |
|  | `.icon-dislike` | Added |
|  | `.icon-menu` | Added |
|  | `.icon-plus` | Added |
|  | `.icon-hyphen` | Added |
|  | `.icon-print` | Added |
|  | `.icon-redirect` | Added |
|  | `.icon-refresh` | Added |
|  | `.icon-replay` | Added |
|  | `.icon-share` | Added |
|  | `.icon-search` | Added |
|  | `.icon-settings` | Added |
|  | `.icon-sync` | Added |
|  | `.icon-star` | Added |
|  | `.icon-tag` | Added |
|  | `.icon-upload` | Added |
|  | `.icon-uploadcloud` | Added |
|  | `.icon-contract` | Added |
|  | `.icon-expand` | Added |
|  | `.icon-scaledown` | Added |
|  | `.icon-scaleup` | Added |
|  | `a` | Added |
|  | `.icon-up` | Added |
|  | `.icon-right` | Added |
|  | `.icon-down` | Added |
|  | `.icon-left` | Added |
|  | `.icon-directup` | Added |
|  | `.icon-directright` | Added |
|  | `.icon-dropdown` | Added |
|  | `.icon-directleft` | Added |
|  | `.icon-navigateup` | Added |
|  | `.icon-navigateright` | Added |
|  | `.icon-navigatedown` | Added |
|  | `.icon-navigateleft` | Added |
|  | `.icon-calculator` | Added |
|  | `.icon-barchart` | Added |
|  | `.icon-piechart` | Added |
|  | `.icon-stock` | Added |
|  | `.icon-envelope` | Added |
|  | `.icon-phone` | Added |
|  | `.icon-rss` | Added |
|  | `.icon-rss-alt` | Added |
|  | `.icon-rotaryphone` | Added |
|  | `.icon-link` | Added |
|  | `.icon-link-alt` | Added |
|  | `.icon-file` | Added |
|  | `.icon-files` | Added |
|  | `.icon-folder` | Added |
|  | `.icon-index` | Added |
|  | `.icon-storagebox` | Added |
|  | `.icon-burst` | Added |
|  | `.icon-cart` | Added |
|  | `.icon-creditcard` | Added |
|  | `.icon-emptycart` | Added |
|  | `.icon-compose` | Added |
|  | `.icon-grid` | Added |
|  | `.icon-layers` | Added |
|  | `.icon-layout` | Added |
|  | `.icon-list` | Added |
|  | `.icon-flag` | Added |
|  | `.icon-reply` | Added |
|  | `.icon-thumbnails` | Added |
|  | `.icon-write` | Added |
|  | `.icon-compass` | Added |
|  | `.icon-crosshair` | Added |
|  | `.icon-globe` | Added |
|  | `.icon-location` | Added |
|  | `.icon-map` | Added |
|  | `.icon-navigate` | Added |
|  | `.icon-signpost` | Added |
|  | `.icon-play` | Added |
|  | `.icon-pause` | Added |
|  | `.icon-stop` | Added |
|  | `.icon-rewind` | Added |
|  | `.icon-fastforward` | Added |
|  | `.icon-skipback` | Added |
|  | `.icon-skipforward` | Added |
|  | `.icon-record` | Added |
|  | `.icon-volume` | Added |
|  | `.icon-camera` | Added |
|  | `.icon-headphones` | Added |
|  | `.icon-mic` | Added |
|  | `.icon-music` | Added |
|  | `.icon-picture` | Added |
|  | `.icon-video` | Added |
|  | `.icon-book` | Added |
|  | `.icon-box` | Added |
|  | `.icon-briefcase` | Added |
|  | `.icon-bug` | Added |
|  | `.icon-chat` | Added |
|  | `.icon-clipboard` | Added |
|  | `.icon-code` | Added |
|  | `.icon-contacts` | Added |
|  | `.icon-dashboard` | Added |
|  | `.icon-flask` | Added |
|  | `.icon-heart` | Added |
|  | `.icon-home` | Added |
|  | `.icon-key` | Added |
|  | `.icon-lightbulb` | Added |
|  | `.icon-lightning` | Added |
|  | `.icon-lock` | Added |
|  | `.icon-unlock` | Added |
|  | `.icon-notebook` | Added |
|  | `.icon-notifications` | Added |
|  | `.icon-pin` | Added |
|  | `.icon-pinboard` | Added |
|  | `.icon-planet` | Added |
|  | `.icon-poo` | Added |
|  | `.icon-puzzle` | Added |
|  | `.icon-recycle` | Added |
|  | `.icon-recycle-alt` | Added |
|  | `.icon-screwdriver` | Added |
|  | `.icon-thermometer` | Added |
|  | `.icon-toolbox` | Added |
|  | `.icon-user` | Added |
|  | `.icon-users` | Added |
|  | `.icon-utensils` | Added |
|  | `.icon-view` | Added |
|  | `.icon-wheelchair` | Added |
|  | `.icon-wrench` | Added |
|  | `.icon-alert` | Added |
|  | `.icon-check` | Added |
|  | `.icon-info` | Added |
|  | `.icon-megaphone` | Added |
|  | `.icon-android` | Added |
|  | `.icon-appleinc` | Added |
|  | `.icon-desktop` | Added |
|  | `.icon-cloud` | Added |
|  | `.icon-laptop` | Added |
|  | `.icon-tablet` | Added |
|  | `.icon-smartphone` | Added |
|  | `.icon-tv` | Added |
|  | `.icon-wifi` | Added |
|  | `.icon-calendar` | Added |
|  | `.icon-clock` | Added |
|  | `.icon-watch` | Added |
|  | `.icon-infinity` | Added |
|  | `.icon-bike` | Added |
|  | `.icon-car` | Added |
|  | `.icon-plane` | Added |
|  | `.icon-filter` | Added |
|  | `.icon-checkbox-empty` | Added |
|  | `.icon-checkbox-filled` | Added |
|  | `.icon-radio-empty` | Added |
|  | `.icon-radio-filled` | Added |
|  | `.profile-photo-mini` | Added |
|  | `.profile-details-mini` | Added |
|  | `.profile-single-details` | Added |
|  | `.font-size-secondary` | Added |
|  | `.font-size-minimum` | Added |
|  | `.font-size-maximum` | Added |
|  | `.font-size-1` | Added |
|  | `.font-size-2` | Added |
|  | `.font-size-3` | Added |
|  | `.font-size-4` | Added |
|  | `.font-size-5` | Added |
|  | `.font-size-6` | Added |
|  | `.calendar-list-topic` | Added |
|  | `.search-submit` | Added |
|  | `.cf-table` | Added |
|  | `.cf-section-title` | Added |
|  | `.cf-section-dates` | Added |
|  | `.profile-format-default` | Added |
|  | `.profile-photo-default` | Added |
|  | `.profile-format-basic` | Added |
|  | `.profile-photo-basic` | Added |
|  | `.profile-link-advanced` | Added |
|  | `.profile-photo-advanced` | Added |
|  | `.profile-email-mini` | Added |
|  | `.search-field` | Added |
|  | `.profile-details-label` | Added |
|  | `.profile-details-list` | Added |
|  | `.profile-details-item` | Added |
|  | `.has-footer-info` | Added |
|  | `.has-footer-links` | Added |
|  | `.has-footer-social` | Added |
|  | `.has-branding` | Added |

### Unchanged

| Responsive 1.x | Responsive 2.x | Status |
| ------------- | ------------- | -----------|
| `.container`  | `.container`  | No change |
| `.content-container`  | `.content-container`  | No change |
| `.footbar-container` | `.footbar-container`  | No change |
| `.sidebar` | `.sidebar` | No change |
| `.row` | `.row` | No change |
| `.masthead` | `.masthead` | No change |
| `.masthead-container` | `.masthead-container` | No change |
| `.footbar` | `.footbar` | No change |
| `.paging-navigation` | `.paging-navigation` | No change |
| `.profile-listing` | `.profile-listing` | No change |
| `.gallery` | `.gallery` | No change |
| `.gallery-columns-1` | `.gallery-columns-1` | No change |
| `.gallery-columns-2` | `.gallery-columns-2` | No change |
| `.gallery-columns-3` | `.gallery-columns-3` | No change |
| `.gallery-columns-4` | `.gallery-columns-4` | No change |
| `.gallery-columns-5` | `.gallery-columns-5` | No change |
| `.gallery-columns-6` | `.gallery-columns-6` | No change |
| `.gallery-columns-7` | `.gallery-columns-7` | No change |
| `.gallery-columns-8` | `.gallery-columns-8` | No change |
| `.gallery-columns-9` | `.gallery-columns-9` | No change |
| `.gallery-item` | `.gallery-item` | No change |
| `.brand-masterplate` | `.brand-masterplate` | No change |
| `.brand-bumclogo` | `.brand-bumclogo` | No change |
| `.brand-bumclogo` | `.brand-bumclogo` | No change |
| `.wrapper` | `.wrapper` | No change |
| `.content` | `.content` | No change |
| `.content-area` | `.content-area` | No change |
| `.col-margin-parent` | `.col-margin-parent` | No change |
| `.col-xs-margin-parent` | `.col-xs-margin-parent` | No change |
| `.col-sm-margin-parent` | `.col-sm-margin-parent` | No change |
| `.col-md-margin-parent` | `.col-md-margin-parent` | No change |
| `.col-lg-margin-parent` | `.col-lg-margin-parent` | No change |
| `.col-0` | `.col-0` | No change |
| `.col-1` | `.col-1` | No change |
| `.col-2` | `.col-2` | No change |
| `.col-quarter` | `.col-quarter` | No change |
| `.col-3` | `.col-3` | No change |
| `.col-third` | `.col-third` | No change |
| `.col-4` | `.col-4` | No change |
| `.col-5` | `.col-5` | No change |
| `.col-half` | `.col-half` half No change |
| `.col-6` | `.col-6` | No change |
| `.col-7` | `.col-7` | No change |
| `.col-two-third` | `.col-two-third` | No change |
| `.col-8` | `.col-8` | No change |
| `.col-three-quarter` | `.col-three-quarter` | No change |
| `.col-9` | `.col-9` | No change |
| `.col-10` | `.col-10` | No change |
| `.col-11` | `.col-11` | No change |
| `.col-full` | `.col-full` | No change |
| `.col-12` | `.col-12` | No change |
| `.col-margin-0` | `.col-margin-0` | No change |
| `.col-margin-1` | `.col-margin-1` | No change |
| `.col-margin-2` | `.col-margin-2` | No change |
| `.col-margin-quarter` | `.col-margin-quarter` | No change |
| `.col-margin-3` | `.col-margin-3` | No change |
| `.col-margin-third` | `.col-margin-third` | No change |
| `.col-margin-4` | `.col-margin-4` | No change |
| `.col-margin-5` | `.col-margin-5` | No change |
| `.col-margin-half` | `.col-margin-half` half No change |
| `.col-margin-6` | `.col-margin-6` | No change |
| `.col-margin-7` | `.col-margin-7` | No change |
| `.col-margin-two-third` | `.col-margin-two-third` | No change |
| `.col-margin-8` | `.col-margin-8` | No change |
| `.col-margin-three-quarter` | `.col-margin-three-quarter` | No change |
| `.col-margin-9` | `.col-margin-9` | No change |
| `.col-margin-10` | `.col-margin-10` | No change |
| `.col-margin-11` | `.col-margin-11` | No change |
| `.col-margin-full` | `.col-margin-full` | No change |
| `.col-margin-12` | `.col-margin-12` | No change |
| `.col-push-0` | `.col-push-0` | No change |
| `.col-push-1` | `.col-push-1` | No change |
| `.col-push-2` | `.col-push-2` | No change |
| `.col-push-quarter` | `.col-push-quarter` | No change |
| `.col-push-3` | `.col-push-3` | No change |
| `.col-push-third` | `.col-push-third` | No change |
| `.col-push-4` | `.col-push-4` | No change |
| `.col-push-5` | `.col-push-5` | No change |
| `.col-push-half` | `.col-push-half` half No change |
| `.col-push-6` | `.col-push-6` | No change |
| `.col-push-7` | `.col-push-7` | No change |
| `.col-push-two-third` | `.col-push-two-third` | No change |
| `.col-push-8` | `.col-push-8` | No change |
| `.col-push-three-quarter` | `.col-push-three-quarter` | No change |
| `.col-push-9` | `.col-push-9` | No change |
| `.col-push-10` | `.col-push-10` | No change |
| `.col-push-11` | `.col-push-11` | No change |
| `.col-push-full` | `.col-push-full` | No change |
| `.col-push-12` | `.col-push-12` | No change |
| `.col-pull-0` | `.col-pull-0` | No change |
| `.col-pull-1` | `.col-pull-1` | No change |
| `.col-pull-2` | `.col-pull-2` | No change |
| `.col-pull-quarter` | `.col-pull-quarter` | No change |
| `.col-pull-3` | `.col-pull-3` | No change |
| `.col-pull-third` | `.col-pull-third` | No change |
| `.col-pull-4` | `.col-pull-4` | No change |
| `.col-pull-5` | `.col-pull-5` | No change |
| `.col-pull-half` | `.col-pull-half` half No change |
| `.col-pull-6` | `.col-pull-6` | No change |
| `.col-pull-7` | `.col-pull-7` | No change |
| `.col-pull-two-third` | `.col-pull-two-third` | No change |
| `.col-pull-8` | `.col-pull-8` | No change |
| `.col-pull-three-quarter` | `.col-pull-three-quarter` | No change |
| `.col-pull-9` | `.col-pull-9` | No change |
| `.col-pull-10` | `.col-pull-10` | No change |
| `.col-pull-11` | `.col-pull-11` | No change |
| `.col-pull-full` | `.col-pull-full` | No change |
| `.col-pull-12` | `.col-pull-12` | No change |
| `.col-offset-0` | `.col-offset-0` | No change |
| `.col-offset-1` | `.col-offset-1` | No change |
| `.col-offset-2` | `.col-offset-2` | No change |
| `.col-offset-quarter` | `.col-offset-quarter` | No change |
| `.col-offset-3` | `.col-offset-3` | No change |
| `.col-offset-third` | `.col-offset-third` | No change |
| `.col-offset-4` | `.col-offset-4` | No change |
| `.col-offset-5` | `.col-offset-5` | No change |
| `.col-offset-half` | `.col-offset-half` half No change |
| `.col-offset-6` | `.col-offset-6` | No change |
| `.col-offset-7` | `.col-offset-7` | No change |
| `.col-offset-two-third` | `.col-offset-two-third` | No change |
| `.col-offset-8` | `.col-offset-8` | No change |
| `.col-offset-three-quarter` | `.col-offset-three-quarter` | No change |
| `.col-offset-9` | `.col-offset-9` | No change |
| `.col-offset-10` | `.col-offset-10` | No change |
| `.col-offset-11` | `.col-offset-11` | No change |
| `.col-offset-full` | `.col-offset-full` | No change |
| `.col-offset-12` | `.col-offset-12` | No change |
| `.col-xs-0` | `.col-xs-0` | No change |
| `.col-xs-1` | `.col-xs-1` | No change |
| `.col-xs-2` | `.col-xs-2` | No change |
| `.col-xs-quarter` | `.col-xs-3` | No change |
| `.col-xs-3` | `.col-xs-3` | No change |
| `.col-xs-third` | `.col-xs-4` | No change |
| `.col-xs-4` | `.col-xs-4` | No change |
| `.col-xs-5` | `.col-xs-5` | No change |
| `.col-xs-half` | `.col-xs-half` | No change |
| `.col-xs-6` | `.col-xs-6` | No change |
| `.col-xs-7` | `.col-xs-7` | No change |
| `.col-xs-two-third` | `.col-xs-8` | No change |
| `.col-xs-8` | `.col-xs-8` | No change |
| `.col-xs-three-quarter` | `.col-xs-9` | No change |
| `.col-xs-9` | `.col-xs-9` | No change |
| `.col-xs-10` | `.col-xs-10` | No change |
| `.col-xs-11` | `.col-xs-11` | No change |
| `.col-xs-full` | `.col-xs-12` | No change |
| `.col-xs-12` | `.col-xs-12` | No change |
| `.col-xs-margin-0` | `.col-xs-margin-0` | No change |
| `.col-xs-margin-1` | `.col-xs-margin-1` | No change |
| `.col-xs-margin-2` | `.col-xs-margin-2` | No change |
| `.col-xs-margin-quarter` | `.col-xs-margin-3` | No change |
| `.col-xs-margin-3` | `.col-xs-margin-3` | No change |
| `.col-xs-margin-third` | `.col-xs-margin-4` | No change |
| `.col-xs-margin-4` | `.col-xs-margin-4` | No change |
| `.col-xs-margin-5` | `.col-xs-margin-5` | No change |
| `.col-xs-margin-half` | `.col-xs-margin-half` | No change |
| `.col-xs-margin-6` | `.col-xs-margin-6` | No change |
| `.col-xs-margin-7` | `.col-xs-margin-7` | No change |
| `.col-xs-margin-two-third` | `.col-xs-margin-8` | No change |
| `.col-xs-margin-8` | `.col-xs-margin-8` | No change |
| `.col-xs-margin-three-quarter` | `.col-xs-margin-9` | No change |
| `.col-xs-margin-9` | `.col-xs-margin-9` | No change |
| `.col-xs-margin-10` | `.col-xs-margin-10` | No change |
| `.col-xs-margin-11` | `.col-xs-margin-11` | No change |
| `.col-xs-margin-full` | `.col-xs-margin-12` | No change |
| `.col-xs-margin-12` | `.col-xs-margin-12` | No change |
| `.col-xs-push-0` | `.col-xs-push-0` | No change |
| `.col-xs-push-1` | `.col-xs-push-1` | No change |
| `.col-xs-push-2` | `.col-xs-push-2` | No change |
| `.col-xs-push-quarter` | `.col-xs-push-3` | No change |
| `.col-xs-push-3` | `.col-xs-push-3` | No change |
| `.col-xs-push-third` | `.col-xs-push-4` | No change |
| `.col-xs-push-4` | `.col-xs-push-4` | No change |
| `.col-xs-push-5` | `.col-xs-push-5` | No change |
| `.col-xs-push-half` | `.col-xs-push-half` | No change |
| `.col-xs-push-6` | `.col-xs-push-6` | No change |
| `.col-xs-push-7` | `.col-xs-push-7` | No change |
| `.col-xs-push-two-third` | `.col-xs-push-8` | No change |
| `.col-xs-push-8` | `.col-xs-push-8` | No change |
| `.col-xs-push-three-quarter` | `.col-xs-push-9` | No change |
| `.col-xs-push-9` | `.col-xs-push-9` | No change |
| `.col-xs-push-10` | `.col-xs-push-10` | No change |
| `.col-xs-push-11` | `.col-xs-push-11` | No change |
| `.col-xs-push-full` | `.col-xs-push-12` | No change |
| `.col-xs-push-12` | `.col-xs-push-12` | No change |
| `.col-xs-pull-0` | `.col-xs-pull-0` | No change |
| `.col-xs-pull-1` | `.col-xs-pull-1` | No change |
| `.col-xs-pull-2` | `.col-xs-pull-2` | No change |
| `.col-xs-pull-quarter` | `.col-xs-pull-3` | No change |
| `.col-xs-pull-3` | `.col-xs-pull-3` | No change |
| `.col-xs-pull-third` | `.col-xs-pull-4` | No change |
| `.col-xs-pull-4` | `.col-xs-pull-4` | No change |
| `.col-xs-pull-5` | `.col-xs-pull-5` | No change |
| `.col-xs-pull-half` | `.col-xs-pull-half` | No change |
| `.col-xs-pull-6` | `.col-xs-pull-6` | No change |
| `.col-xs-pull-7` | `.col-xs-pull-7` | No change |
| `.col-xs-pull-two-third` | `.col-xs-pull-8` | No change |
| `.col-xs-pull-8` | `.col-xs-pull-8` | No change |
| `.col-xs-pull-three-quarter` | `.col-xs-pull-9` | No change |
| `.col-xs-pull-9` | `.col-xs-pull-9` | No change |
| `.col-xs-pull-10` | `.col-xs-pull-10` | No change |
| `.col-xs-pull-11` | `.col-xs-pull-11` | No change |
| `.col-xs-pull-full` | `.col-xs-pull-12` | No change |
| `.col-xs-pull-12` | `.col-xs-pull-12` | No change |
| `.col-xs-offset-0` | `.col-xs-offset-0` | No change |
| `.col-xs-offset-1` | `.col-xs-offset-1` | No change |
| `.col-xs-offset-2` | `.col-xs-offset-2` | No change |
| `.col-xs-offset-quarter` | `.col-xs-offset-3` | No change |
| `.col-xs-offset-3` | `.col-xs-offset-3` | No change |
| `.col-xs-offset-third` | `.col-xs-offset-4` | No change |
| `.col-xs-offset-4` | `.col-xs-offset-4` | No change |
| `.col-xs-offset-5` | `.col-xs-offset-5` | No change |
| `.col-xs-offset-half` | `.col-xs-offset-half` | No change |
| `.col-xs-offset-6` | `.col-xs-offset-6` | No change |
| `.col-xs-offset-7` | `.col-xs-offset-7` | No change |
| `.col-xs-offset-two-third` | `.col-xs-offset-8` | No change |
| `.col-xs-offset-8` | `.col-xs-offset-8` | No change |
| `.col-xs-offset-three-quarter` | `.col-xs-offset-9` | No change |
| `.col-xs-offset-9` | `.col-xs-offset-9` | No change |
| `.col-xs-offset-10` | `.col-xs-offset-10` | No change |
| `.col-xs-offset-11` | `.col-xs-offset-11` | No change |
| `.col-xs-offset-full` | `.col-xs-offset-12` | No change |
| `.col-xs-offset-12` | `.col-xs-offset-12` | No change |
| `.col-sm-0` | `.col-sm-0` | No change |
| `.col-sm-1` | `.col-sm-1` | No change |
| `.col-sm-2` | `.col-sm-2` | No change |
| `.col-sm-quarter` | `.col-sm-3` | No change |
| `.col-sm-3` | `.col-sm-3` | No change |
| `.col-sm-third` | `.col-sm-4` | No change |
| `.col-sm-4` | `.col-sm-4` | No change |
| `.col-sm-5` | `.col-sm-5` | No change |
| `.col-sm-half` | `.col-sm-half` | No change |
| `.col-sm-6` | `.col-sm-6` | No change |
| `.col-sm-7` | `.col-sm-7` | No change |
| `.col-sm-two-third` | `.col-sm-8` | No change |
| `.col-sm-8` | `.col-sm-8` | No change |
| `.col-sm-three-quarter` | `.col-sm-9` | No change |
| `.col-sm-9` | `.col-sm-9` | No change |
| `.col-sm-10` | `.col-sm-10` | No change |
| `.col-sm-11` | `.col-sm-11` | No change |
| `.col-sm-full` | `.col-sm-12` | No change |
| `.col-sm-12` | `.col-sm-12` | No change |
| `.col-sm-margin-0` | `.col-sm-margin-0` | No change |
| `.col-sm-margin-1` | `.col-sm-margin-1` | No change |
| `.col-sm-margin-2` | `.col-sm-margin-2` | No change |
| `.col-sm-margin-quarter` | `.col-sm-margin-3` | No change |
| `.col-sm-margin-3` | `.col-sm-margin-3` | No change |
| `.col-sm-margin-third` | `.col-sm-margin-4` | No change |
| `.col-sm-margin-4` | `.col-sm-margin-4` | No change |
| `.col-sm-margin-5` | `.col-sm-margin-5` | No change |
| `.col-sm-margin-half` | `.col-sm-margin-half` | No change |
| `.col-sm-margin-6` | `.col-sm-margin-6` | No change |
| `.col-sm-margin-7` | `.col-sm-margin-7` | No change |
| `.col-sm-margin-two-third` | `.col-sm-margin-8` | No change |
| `.col-sm-margin-8` | `.col-sm-margin-8` | No change |
| `.col-sm-margin-three-quarter` | `.col-sm-margin-9` | No change |
| `.col-sm-margin-9` | `.col-sm-margin-9` | No change |
| `.col-sm-margin-10` | `.col-sm-margin-10` | No change |
| `.col-sm-margin-11` | `.col-sm-margin-11` | No change |
| `.col-sm-margin-full` | `.col-sm-margin-12` | No change |
| `.col-sm-margin-12` | `.col-sm-margin-12` | No change |
| `.col-sm-push-0` | `.col-sm-push-0` | No change |
| `.col-sm-push-1` | `.col-sm-push-1` | No change |
| `.col-sm-push-2` | `.col-sm-push-2` | No change |
| `.col-sm-push-quarter` | `.col-sm-push-3` | No change |
| `.col-sm-push-3` | `.col-sm-push-3` | No change |
| `.col-sm-push-third` | `.col-sm-push-4` | No change |
| `.col-sm-push-4` | `.col-sm-push-4` | No change |
| `.col-sm-push-5` | `.col-sm-push-5` | No change |
| `.col-sm-push-half` | `.col-sm-push-half` | No change |
| `.col-sm-push-6` | `.col-sm-push-6` | No change |
| `.col-sm-push-7` | `.col-sm-push-7` | No change |
| `.col-sm-push-two-third` | `.col-sm-push-8` | No change |
| `.col-sm-push-8` | `.col-sm-push-8` | No change |
| `.col-sm-push-three-quarter` | `.col-sm-push-9` | No change |
| `.col-sm-push-9` | `.col-sm-push-9` | No change |
| `.col-sm-push-10` | `.col-sm-push-10` | No change |
| `.col-sm-push-11` | `.col-sm-push-11` | No change |
| `.col-sm-push-full` | `.col-sm-push-12` | No change |
| `.col-sm-push-12` | `.col-sm-push-12` | No change |
| `.col-sm-pull-0` | `.col-sm-pull-0` | No change |
| `.col-sm-pull-1` | `.col-sm-pull-1` | No change |
| `.col-sm-pull-2` | `.col-sm-pull-2` | No change |
| `.col-sm-pull-quarter` | `.col-sm-pull-3` | No change |
| `.col-sm-pull-3` | `.col-sm-pull-3` | No change |
| `.col-sm-pull-third` | `.col-sm-pull-4` | No change |
| `.col-sm-pull-4` | `.col-sm-pull-4` | No change |
| `.col-sm-pull-5` | `.col-sm-pull-5` | No change |
| `.col-sm-pull-half` | `.col-sm-pull-half` | No change |
| `.col-sm-pull-6` | `.col-sm-pull-6` | No change |
| `.col-sm-pull-7` | `.col-sm-pull-7` | No change |
| `.col-sm-pull-two-third` | `.col-sm-pull-8` | No change |
| `.col-sm-pull-8` | `.col-sm-pull-8` | No change |
| `.col-sm-pull-three-quarter` | `.col-sm-pull-9` | No change |
| `.col-sm-pull-9` | `.col-sm-pull-9` | No change |
| `.col-sm-pull-10` | `.col-sm-pull-10` | No change |
| `.col-sm-pull-11` | `.col-sm-pull-11` | No change |
| `.col-sm-pull-full` | `.col-sm-pull-12` | No change |
| `.col-sm-pull-12` | `.col-sm-pull-12` | No change |
| `.col-sm-offset-0` | `.col-sm-offset-0` | No change |
| `.col-sm-offset-1` | `.col-sm-offset-1` | No change |
| `.col-sm-offset-2` | `.col-sm-offset-2` | No change |
| `.col-sm-offset-quarter` | `.col-sm-offset-3` | No change |
| `.col-sm-offset-3` | `.col-sm-offset-3` | No change |
| `.col-sm-offset-third` | `.col-sm-offset-4` | No change |
| `.col-sm-offset-4` | `.col-sm-offset-4` | No change |
| `.col-sm-offset-5` | `.col-sm-offset-5` | No change |
| `.col-sm-offset-half` | `.col-sm-offset-half` | No change |
| `.col-sm-offset-6` | `.col-sm-offset-6` | No change |
| `.col-sm-offset-7` | `.col-sm-offset-7` | No change |
| `.col-sm-offset-two-third` | `.col-sm-offset-8` | No change |
| `.col-sm-offset-8` | `.col-sm-offset-8` | No change |
| `.col-sm-offset-three-quarter` | `.col-sm-offset-9` | No change |
| `.col-sm-offset-9` | `.col-sm-offset-9` | No change |
| `.col-sm-offset-10` | `.col-sm-offset-10` | No change |
| `.col-sm-offset-11` | `.col-sm-offset-11` | No change |
| `.col-sm-offset-full` | `.col-sm-offset-12` | No change |
| `.col-sm-offset-12` | `.col-sm-offset-12` | No change |
| `.col-md-0` | `.col-md-0` | No change |
| `.col-md-1` | `.col-md-1` | No change |
| `.col-md-2` | `.col-md-2` | No change |
| `.col-md-quarter` | `.col-md-3` | No change |
| `.col-md-3` | `.col-md-3` | No change |
| `.col-md-third` | `.col-md-4` | No change |
| `.col-md-4` | `.col-md-4` | No change |
| `.col-md-5` | `.col-md-5` | No change |
| `.col-md-half` | `.col-md-half` | No change |
| `.col-md-6` | `.col-md-6` | No change |
| `.col-md-7` | `.col-md-7` | No change |
| `.col-md-two-third` | `.col-md-8` | No change |
| `.col-md-8` | `.col-md-8` | No change |
| `.col-md-three-quarter` | `.col-md-9` | No change |
| `.col-md-9` | `.col-md-9` | No change |
| `.col-md-10` | `.col-md-10` | No change |
| `.col-md-11` | `.col-md-11` | No change |
| `.col-md-full` | `.col-md-12` | No change |
| `.col-md-12` | `.col-md-12` | No change |
| `.col-md-margin-0` | `.col-md-margin-0` | No change |
| `.col-md-margin-1` | `.col-md-margin-1` | No change |
| `.col-md-margin-2` | `.col-md-margin-2` | No change |
| `.col-md-margin-quarter` | `.col-md-margin-3` | No change |
| `.col-md-margin-3` | `.col-md-margin-3` | No change |
| `.col-md-margin-third` | `.col-md-margin-4` | No change |
| `.col-md-margin-4` | `.col-md-margin-4` | No change |
| `.col-md-margin-5` | `.col-md-margin-5` | No change |
| `.col-md-margin-half` | `.col-md-margin-half` | No change |
| `.col-md-margin-6` | `.col-md-margin-6` | No change |
| `.col-md-margin-7` | `.col-md-margin-7` | No change |
| `.col-md-margin-two-third` | `.col-md-margin-8` | No change |
| `.col-md-margin-8` | `.col-md-margin-8` | No change |
| `.col-md-margin-three-quarter` | `.col-md-margin-9` | No change |
| `.col-md-margin-9` | `.col-md-margin-9` | No change |
| `.col-md-margin-10` | `.col-md-margin-10` | No change |
| `.col-md-margin-11` | `.col-md-margin-11` | No change |
| `.col-md-margin-full` | `.col-md-margin-12` | No change |
| `.col-md-margin-12` | `.col-md-margin-12` | No change |
| `.col-md-push-0` | `.col-md-push-0` | No change |
| `.col-md-push-1` | `.col-md-push-1` | No change |
| `.col-md-push-2` | `.col-md-push-2` | No change |
| `.col-md-push-quarter` | `.col-md-push-3` | No change |
| `.col-md-push-3` | `.col-md-push-3` | No change |
| `.col-md-push-third` | `.col-md-push-4` | No change |
| `.col-md-push-4` | `.col-md-push-4` | No change |
| `.col-md-push-5` | `.col-md-push-5` | No change |
| `.col-md-push-half` | `.col-md-push-half` | No change |
| `.col-md-push-6` | `.col-md-push-6` | No change |
| `.col-md-push-7` | `.col-md-push-7` | No change |
| `.col-md-push-two-third` | `.col-md-push-8` | No change |
| `.col-md-push-8` | `.col-md-push-8` | No change |
| `.col-md-push-three-quarter` | `.col-md-push-9` | No change |
| `.col-md-push-9` | `.col-md-push-9` | No change |
| `.col-md-push-10` | `.col-md-push-10` | No change |
| `.col-md-push-11` | `.col-md-push-11` | No change |
| `.col-md-push-full` | `.col-md-push-12` | No change |
| `.col-md-push-12` | `.col-md-push-12` | No change |
| `.col-md-pull-0` | `.col-md-pull-0` | No change |
| `.col-md-pull-1` | `.col-md-pull-1` | No change |
| `.col-md-pull-2` | `.col-md-pull-2` | No change |
| `.col-md-pull-quarter` | `.col-md-pull-3` | No change |
| `.col-md-pull-3` | `.col-md-pull-3` | No change |
| `.col-md-pull-third` | `.col-md-pull-4` | No change |
| `.col-md-pull-4` | `.col-md-pull-4` | No change |
| `.col-md-pull-5` | `.col-md-pull-5` | No change |
| `.col-md-pull-half` | `.col-md-pull-half` | No change |
| `.col-md-pull-6` | `.col-md-pull-6` | No change |
| `.col-md-pull-7` | `.col-md-pull-7` | No change |
| `.col-md-pull-two-third` | `.col-md-pull-8` | No change |
| `.col-md-pull-8` | `.col-md-pull-8` | No change |
| `.col-md-pull-three-quarter` | `.col-md-pull-9` | No change |
| `.col-md-pull-9` | `.col-md-pull-9` | No change |
| `.col-md-pull-10` | `.col-md-pull-10` | No change |
| `.col-md-pull-11` | `.col-md-pull-11` | No change |
| `.col-md-pull-full` | `.col-md-pull-12` | No change |
| `.col-md-pull-12` | `.col-md-pull-12` | No change |
| `.col-md-offset-0` | `.col-md-offset-0` | No change |
| `.col-md-offset-1` | `.col-md-offset-1` | No change |
| `.col-md-offset-2` | `.col-md-offset-2` | No change |
| `.col-md-offset-quarter` | `.col-md-offset-3` | No change |
| `.col-md-offset-3` | `.col-md-offset-3` | No change |
| `.col-md-offset-third` | `.col-md-offset-4` | No change |
| `.col-md-offset-4` | `.col-md-offset-4` | No change |
| `.col-md-offset-5` | `.col-md-offset-5` | No change |
| `.col-md-offset-half` | `.col-md-offset-half` | No change |
| `.col-md-offset-6` | `.col-md-offset-6` | No change |
| `.col-md-offset-7` | `.col-md-offset-7` | No change |
| `.col-md-offset-two-third` | `.col-md-offset-8` | No change |
| `.col-md-offset-8` | `.col-md-offset-8` | No change |
| `.col-md-offset-three-quarter` | `.col-md-offset-9` | No change |
| `.col-md-offset-9` | `.col-md-offset-9` | No change |
| `.col-md-offset-10` | `.col-md-offset-10` | No change |
| `.col-md-offset-11` | `.col-md-offset-11` | No change |
| `.col-md-offset-full` | `.col-md-offset-12` | No change |
| `.col-md-offset-12` | `.col-md-offset-12` | No change |
| `.col-lg-0` | `.col-lg-0` | No change |
| `.col-lg-1` | `.col-lg-1` | No change |
| `.col-lg-2` | `.col-lg-2` | No change |
| `.col-lg-quarter` | `.col-lg-quarter` | No change |
| `.col-lg-3` | `.col-lg-3` | No change |
| `.col-lg-third` | `.col-lg-third` | No change |
| `.col-lg-4` | `.col-lg-4` | No change |
| `.col-lg-5` | `.col-lg-5` | No change |
| `.col-lg-half` | `.col-lg-half` | No change |
| `.col-lg-6` | `.col-lg-6` | No change |
| `.col-lg-7` | `.col-lg-7` | No change |
| `.col-lg-two-third` | `.col-lg-two-third` | No change |
| `.col-lg-8` | `.col-lg-8` | No change |
| `.col-lg-three-quarter` | `.col-lg-three-quarter` | No change |
| `.col-lg-9` | `.col-lg-9` | No change |
| `.col-lg-10` | `.col-lg-10` | No change |
| `.col-lg-11` | `.col-lg-11` | No change |
| `.col-lg-full` | `.col-lg-full` | No change |
| `.col-lg-12` | `.col-lg-12` | No change |
| `.col-lg-margin-0` | `.col-lg-margin-0` | No change |
| `.col-lg-margin-1` | `.col-lg-margin-1` | No change |
| `.col-lg-margin-2` | `.col-lg-margin-2` | No change |
| `.col-lg-margin-quarter` | `.col-lg-margin-quarter` | No change |
| `.col-lg-margin-3` | `.col-lg-margin-3` | No change |
| `.col-lg-margin-third` | `.col-lg-margin-third` | No change |
| `.col-lg-margin-4` | `.col-lg-margin-4` | No change |
| `.col-lg-margin-5` | `.col-lg-margin-5` | No change |
| `.col-lg-margin-half` | `.col-lg-margin-half` | No change |
| `.col-lg-margin-6` | `.col-lg-margin-6` | No change |
| `.col-lg-margin-7` | `.col-lg-margin-7` | No change |
| `.col-lg-margin-two-third` | `.col-lg-margin-two-third` | No change |
| `.col-lg-margin-8` | `.col-lg-margin-8` | No change |
| `.col-lg-margin-three-quarter` | `.col-lg-margin-three-quarter` | No change |
| `.col-lg-margin-9` | `.col-lg-margin-9` | No change |
| `.col-lg-margin-10` | `.col-lg-margin-10` | No change |
| `.col-lg-margin-11` | `.col-lg-margin-11` | No change |
| `.col-lg-margin-full` | `.col-lg-margin-full` | No change |
| `.col-lg-margin-12` | `.col-lg-margin-12` | No change |
| `.col-lg-push-0` | `.col-lg-push-0` | No change |
| `.col-lg-push-1` | `.col-lg-push-1` | No change |
| `.col-lg-push-2` | `.col-lg-push-2` | No change |
| `.col-lg-push-quarter` | `.col-lg-push-quarter` | No change |
| `.col-lg-push-3` | `.col-lg-push-3` | No change |
| `.col-lg-push-third` | `.col-lg-push-third` | No change |
| `.col-lg-push-4` | `.col-lg-push-4` | No change |
| `.col-lg-push-5` | `.col-lg-push-5` | No change |
| `.col-lg-push-half` | `.col-lg-push-half` | No change |
| `.col-lg-push-6` | `.col-lg-push-6` | No change |
| `.col-lg-push-7` | `.col-lg-push-7` | No change |
| `.col-lg-push-two-third` | `.col-lg-push-two-third` | No change |
| `.col-lg-push-8` | `.col-lg-push-8` | No change |
| `.col-lg-push-three-quarter` | `.col-lg-push-three-quarter` | No change |
| `.col-lg-push-9` | `.col-lg-push-9` | No change |
| `.col-lg-push-10` | `.col-lg-push-10` | No change |
| `.col-lg-push-11` | `.col-lg-push-11` | No change |
| `.col-lg-push-full` | `.col-lg-push-full` | No change |
| `.col-lg-push-12` | `.col-lg-push-12` | No change |
| `.col-lg-pull-0` | `.col-lg-pull-0` | No change |
| `.col-lg-pull-1` | `.col-lg-pull-1` | No change |
| `.col-lg-pull-2` | `.col-lg-pull-2` | No change |
| `.col-lg-pull-quarter` | `.col-lg-pull-quarter` | No change |
| `.col-lg-pull-3` | `.col-lg-pull-3` | No change |
| `.col-lg-pull-third` | `.col-lg-pull-third` | No change |
| `.col-lg-pull-4` | `.col-lg-pull-4` | No change |
| `.col-lg-pull-5` | `.col-lg-pull-5` | No change |
| `.col-lg-pull-half` | `.col-lg-pull-half` | No change |
| `.col-lg-pull-6` | `.col-lg-pull-6` | No change |
| `.col-lg-pull-7` | `.col-lg-pull-7` | No change |
| `.col-lg-pull-two-third` | `.col-lg-pull-two-third` | No change |
| `.col-lg-pull-8` | `.col-lg-pull-8` | No change |
| `.col-lg-pull-three-quarter` | `.col-lg-pull-three-quarter` | No change |
| `.col-lg-pull-9` | `.col-lg-pull-9` | No change |
| `.col-lg-pull-10` | `.col-lg-pull-10` | No change |
| `.col-lg-pull-11` | `.col-lg-pull-11` | No change |
| `.col-lg-pull-full` | `.col-lg-pull-full` | No change |
| `.col-lg-pull-12` | `.col-lg-pull-12` | No change |
| `.col-lg-offset-0` | `.col-lg-offset-0` | No change |
| `.col-lg-offset-1` | `.col-lg-offset-1` | No change |
| `.col-lg-offset-2` | `.col-lg-offset-2` | No change |
| `.col-lg-offset-quarter` | `.col-lg-offset-quarter` | No change |
| `.col-lg-offset-3` | `.col-lg-offset-3` | No change |
| `.col-lg-offset-third` | `.col-lg-offset-third` | No change |
| `.col-lg-offset-4` | `.col-lg-offset-4` | No change |
| `.col-lg-offset-5` | `.col-lg-offset-5` | No change |
| `.col-lg-offset-half` | `.col-lg-offset-half` | No change |
| `.col-lg-offset-6` | `.col-lg-offset-6` | No change |
| `.col-lg-offset-7` | `.col-lg-offset-7` | No change |
| `.col-lg-offset-two-third` | `.col-lg-offset-two-third` | No change |
| `.col-lg-offset-8` | `.col-lg-offset-8` | No change |
| `.col-lg-offset-three-quarter` | `.col-lg-offset-three-quarter` | No change |
| `.col-lg-offset-9` | `.col-lg-offset-9` | No change |
| `.col-lg-offset-10` | `.col-lg-offset-10` | No change |
| `.col-lg-offset-11` | `.col-lg-offset-11` | No change |
| `.col-lg-offset-full` | `.col-lg-offset-full` | No change |
| `.col-lg-offset-12` | `.col-lg-offset-12` | No change |
| `.widget` | `.widget` | No change |
| `.widget_bu_pages` | `.widget_bu_pages` | No change |
| `.widget_nav_menu` | `.widget_nav_menu` | No change |
| `.table-striped` | `.table-striped` | No change |
| `.table-bordered` | `.table-bordered` | No change |
| `.table-horizontal` | `.table-horizontal` | No change |
| `.u-odd` | `.u-odd` | No change |
| `.button` | `.button` | No change |
| `.button-primary` | `.button-primary` | No change |
| `.button-selected` | `.button-selected` | No change |
| `#quicksearch` | `#quicksearch` | No change |
| `#q` | `#q` | No change |
| `.icon-buhub` | `.icon-buhub` | No change |
| `.icon-questionmark` | `.icon-questionmark` | No change |
| `.page-template-no-sidebars` | `.page-template-no-sidebars` | No change |
| `.has-branding` | `.has-branding` | No change |
| `.brand` | `.brand` | No change |
| `.brand-site-description` | `.brand-site-description` | No change |
| `.brand-container` | `.brand-container` | No change |
| `.brand-signature` | `.brand-signature` | No change |
| `.brand-unbranded` | `.brand-unbranded` | No change |
| `.brand-part-logotype` | `.brand-part-logotype` | No change |
| `.brand-part-parent` | `.brand-part-parent` | No change |
| `.brand-part-subparent` | `.brand-part-subparent` | No change |
| `.brand-part-sitename` | `.brand-part-sitename` | No change |
| `.has-parent` | `.has-parent` | No change |
| `.edit-link` | `.edit-link` | No change |
| `.message` | `.message` | No change |
| `.meta` | `.meta` | No change |
| `.bu_collapsible` | `.bu_collapsible` | No change |
| `.alignright` | `.alignright` | No change |
| `.alignleft` | `.alignleft` | No change |
| `.aligncenter` | `.aligncenter` | No change |
| `.wp-caption-text` | `.wp-caption-text` | No change |
| `.bu-slideshow-container` | `.bu-slideshow-container` | No change |
| `.responsive-table` | `.responsive-table` | No change |
| `.comments-area` | `.comments-area` | No change |
| `.comments-list` | `.comments-list` | No change |
| `.comment` | `.comment` | No change |
| `.comment-body` | `.comment-body` | No change |
| `.comment-reply-link` | `.comment-reply-link` | No change |
| `.comment-metadata` | `.comment-metadata` | No change |
| `.comment-respond-title` | `.comment-respond-title` | No change |
| `.comment-author` | `.comment-author` | No change |
| `.comment-content` | `.comment-content` | No change |
| `.comment-respond` | `.comment-respond` | No change |
| `.comment-form` | `.comment-form` | No change |
| `.comment-form-submit` | `.comment-form-submit` | No change |
| `.comment-submit` | `.comment-submit` | No change |
| `.form-tip` | `.form-tip` | No change |
| `.cancel-comment-reply` | `.cancel-comment-reply` | No change |
| `.active` | `.active` | No change |
| `.active_section` | `.active_section` | No change |
| `.current_page_item` | `.current_page_item` | No change |
| `.month` | `.month` | No change |
| `.nav-previous` | `.nav-previous` | No change |
| `.nav-next` | `.nav-next` | No change |
| `.out` | `.out` | No change |
| `.today` | `.today` | No change |
| `.label` | `.label` | No change |
| `.error-404` | `.error-404` | No change |
| `.profile-name` | `.profile-name` | No change |
| `.profile-title` | `.profile-title` | No change |
| `.cf-course` | `.cf-course` | No change |
| `.cf-hub-ind` | `.cf-hub-ind` | No change |
| `.cf-hub-head` | `.cf-hub-head` | No change |
| `.cf-hub-offerings` | `.cf-hub-offerings` | No change |
| `.bu-hub-iconstyles` | `.bu-hub-iconstyles` | No change |
| `.site-description` | `.site-description` | No change |
| `.l-default` | `.l-default` | No change |
