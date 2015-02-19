# Idea Proposals
## Better User Management
Our user management needs some affection as it is quite basic currently, it'd be nice to fix the password reset, have a log of previous login attempts/failures, allow user_extras so extensions can customize the user profiles to suit their needs, allow multiple api keys/per application api keys, revoking, expiring etc.possible relevant issues [#126](/ckan/ideas-and-roadmaps/issues/126), [#112](/ckan/ideas-and-roadmaps/issues/112), [#105](/ckan/ideas-and-roadmaps/issues/105), [#100](/ckan/ideas-and-roadmaps/issues/100), [#101](/ckan/ideas-and-roadmaps/issues/101), [#16](/ckan/ideas-and-roadmaps/issues/16)

## Generic Queue Framework for Background Tasks
We have the datapusher, but there have been suggestions of either expanding or replacing it. Either with celery/redis/whatever. The resource-views migration could of benefited from this, currently, some cli command has to be run which could take a fair amount of time depending on the size of the ckan site, a generic queuing frame work would of made this less painful. see [#65](/ckan/ideas-and-roadmaps/issues/65), [#66](/ckan/ideas-and-roadmaps/issues/66), [#67](/ckan/ideas-and-roadmaps/issues/67), [#80](/ckan/ideas-and-roadmaps/issues/80), [#18](/ckan/ideas-and-roadmaps/issues/18) Also see https://github.com/ckan/ckan/wiki/CKAN-Transformations

## Improve Realtime Capabilities
Extend and improve the current ckanext-realtime see [#56](/ckan/ideas-and-roadmaps/issues/56), [#55](/ckan/ideas-and-roadmaps/issues/55). Perhaps integration with the resource views (new in 2.3) Semi-real time graphs would provide a great visual impact and people would probably end up showing real time graphs in any ckan demo they make.
