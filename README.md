# Instagram System Design

## Introduction
To design a Instagram like service

## Structure to approach System Design Problems

- MVP (Minimum Viable Product)
- Estimate Scale (Whether to Shard / Not Shard / SQL / NoSQL)
    - QPS (Query Per Second)
    - Storage (What amount of storage is required?)
- Design Goals (What are you designing for?)
- API Design
    - Internal Working (How is data stored and cached)

## Defining MVP - Minimum Viable Product

- Upload Photos / Make Posts
- News Feed
- Following People (Follower-Followee)
- User Profile - All posts made by user
- Likes/Reactions/Comments

## Estimating Scale

- Storage
    - 1 billion people (80:20 Principle or 80:19:1)
    - 1% - 10 million - active creators ~ 4 posts each ~ 40 million posts per day
    - 19% - 190 million - passive creators ~ mostly likes / reactions / comments
    - 80% - 800 million - passive consumers ~ mostly read

- Posts
    - Media - photos / videos (500kB-5MB) ~ 1MB * 40M = 40 TB per day
    - Media - metadata (Name, Date, Photo Tag)
    - Other Post Details - creator, timestamp, likes, comments etc 
    - 40M * 500 Bytes ~ 20 GB per day ~ 73 TB (for next 10 years)

- QPS (Query Per Second)
    - 40 M Writes
    - 5 B Reads

## Design Goals

- Low Latency (News Feed)
- Consistent vs Availability (Highly Available, Eventually Consistent) (CAP Theorem)

## API and Schema Design Pre-Sharding

- Check News Feed
- Check Profile - Okay
- Make Post - Okay
- Click Post - Likes/Comments
- Followers/Followings - See/Follow

User -  userId, name, dob, gender
User Followers - userId, followerId
Post - postId, likeCount, commentCount, mediaPath, mediaType
Post Likes - userId, postId
Post Comments - userId, postId, comment

External Storage: to store medias (photos/videos)

How to get a newsfeed? (User -> Followers -> Post)

## Sharding and Storage Design

- Users based Sharding (Consistent Hashing)

## API design Post-Sharding

- Fetching Profile is Easy
- Creation of Post is also not Difficult
- How to generate News Feed?

## News Feed Generation and Caching

- How to generate NewsFeed? Followings can be in any Shards
- One Solution: Cache 20GB * 15 = 300GB

## Component Design Diagram

TODO: Draw a Component Design Diagram
- Web Client
- Load Balancer
- App Servers
- Databases

## Handling Multimedia

- Fetch Media Asynchronously
- How to get data closer to you? Bring data centre closer to you (Region)
- Caching on CDNs (Content Delivery Network) Cloudflare / Akamai / Amazon Cloudfront
- Browser Caching / Local Storage (In Apps)

## Optimising for Mobile

- Delta Fetch

## Summary

- Unconventional caching with recent post meta data
- Medias are heavy, browser should fetch from CDN
- Cache medias locally
- App supports dalta fetch
