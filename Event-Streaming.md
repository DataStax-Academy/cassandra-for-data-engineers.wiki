



Draft
```
update reviews_by_hotel
set flag_processed=true
where hotel_uid=712a2b1e-3932-4be7-85ff-6cd08931bd9b 
and review_uid=91d5fe00-2b60-11b2-8080-808080808080;
```

```
update reviews_by_hotel
set flag_validated=true
where hotel_uid=712a2b1e-3932-4be7-85ff-6cd08931bd9b 
and review_uid=91d5fe00-2b60-11b2-8080-808080808080;
```
