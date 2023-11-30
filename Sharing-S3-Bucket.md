## Sharing via Static website hosting

The end goal is to list bucket's contents like [this](http://alcon-workshop-data-348390760357.s3-website-us-east-1.amazonaws.com/).

Repository [s3-bucket-listing](https://github.com/rufuspollock/s3-bucket-listing) describes how it works and how one can achieve something like that. 

### Minimal setup

In a nutshell you're going to need to:
- allow public access to your bucket in order to be able to list its contents
- prepare the `index.html` file which visitors will see when accessing your static website
- enable static website hosting

The setup that worked for me is as follows.

Allowing public access:
- Go to `Permissions`, unblock *all* in `Block public access`
- Replace *bucketname* with your bucket's name and set `Bucket policy` to this:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::bucketname/*"
        },
        {
            "Sid": "AllowPublicList",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::bucketname"
        }
    ]
}
```
- Set `Cross-origin resource sharing (CORS)` to this:
```json
[
    {
        "AllowedHeaders": [
            "*"
        ],
        "AllowedMethods": [
            "GET"
        ],
        "AllowedOrigins": [
            "*"
        ],
        "ExposeHeaders": []
    }
]
```
After this in `Permissions overview` Access should become "Public".

Preparing `index.html` file and configuring static website hosting:
- Copy `index.html` from [s3-bucket-listing](https://github.com/rufuspollock/s3-bucket-listing), only set `BUCKET_URL` with 'https://*bucketname*.s3.amazonaws.com', upload it to the bucket.
- Go to bucket's `Properties` > `Static website hosting` and enable with hosting type 'Host a static website'. Specify `index.html` as both index document and error document
- After above is all done copy website url from `Properties` > `Static website hosting`.

Finally visit copied url and hopefully it will work. 