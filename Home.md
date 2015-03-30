#プロジェクト一覧
URL | /projects  
メソッド | GET  

## パラメータ
| パラメータ名  | 型 | 内容 | 必須 | 備考 |
|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | ○ |  |
condition | string | ターゲット |  |  |

##レスポンス
```
 {
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {
        "projects": [
            {
                "building_cost": null, 
                "cancel_message": null, 
                "canceled_at": null, 
                "canceled_timestamp": null, 
                "created_at": "2014-06-12 11:44:22", 
                "created_date": "2014年 6月12日", 
                "created_timestamp": 1402541062, 
                "id": 3, 
                "job": {
                    "created_at": "2014-06-12 11:41:15", 
                    "created_date": "2014年 6月12日", 
                    "created_timestamp": 1402540875, 
                    "expired_at": "2014-06-13T11:00:00+09:00", 
                    "expired_timestamp": 1402624800, 
                    "id": 12, 
                    "message": null, 
                    "plan_updated_at": null, 
                    "plan_updated_timestamp": null, 
                    "public": true, 
                    "reason_why_nobody_chosen_code": null, 
                    "show_reason_why_nobody_chosen": null, 
                    "status": 4, 
                    "title": "大工事タイトル", 
                    "updated_at": "2014-06-12 11:44:22", 
                    "updated_date": "2014年 6月12日", 
                    "updated_timestamp": 1402541062
                }, 
                "next_events": [
                    {
                        "description": "", 
                        "id": 10, 
                        "name": "土地が決まりました"
                    }, 
                    {
                        "description": "", 
                        "id": 20, 
                        "name": "間取りが決まりました"
                    }, 
                    {
                        "description": "", 
                        "id": 30, 
                        "name": "地盤調査しました"
                    }, 
                    {
                        "description": "", 
                        "id": 50, 
                        "name": "建築確認申請しました"
                    }, 
                    {
                        "description": "", 
                        "id": 60, 
                        "name": "ローン申込みをしました"
                    }, 
                    {
                        "description": "", 
                        "id": 70, 
                        "name": "地鎮祭をしました"
                    }, 
                    {
                        "description": "", 
                        "id": 80, 
                        "name": "解体工事はじまりました"
                    }, 
                    {
                        "description": "", 
                        "id": 90, 
                        "name": "地盤改良工事はじまりました"
                    }, 
                    {
                        "description": "", 
                        "id": 100, 
                        "name": "基礎工事はじまりました"
                    }, 
                    {
                        "description": "", 
                        "id": 101, 
                        "name": "工事はじまりました"
                    }, 
                    {
                        "description": "", 
                        "id": 110, 
                        "name": "上棟しました"
                    }, 
                    {
                        "description": "", 
                        "id": 120, 
                        "name": "サッシが入りました"
                    }, 
                    {
                        "description": "", 
                        "id": 130, 
                        "name": "外構が仕上がりました"
                    }, 
                    {
                        "description": "", 
                        "id": 140, 
                        "name": "足場が解体されました"
                    }, 
                    {
                        "description": "", 
                        "id": 150, 
                        "name": "工事が完了しました"
                    }
                ], 
                "plan": {
                    "budget": 3000, 
                    "budget_for_site": null, 
                    "created_at": "2014-06-12 11:40:10", 
                    "created_date": "2014年 6月12日", 
                    "created_timestamp": 1402540810, 
                    "date_for_completion": "2014-01-01", 
                    "details": "詳細な要望,詳細な要望", 
                    first_image_photo"": {"
                        "height": 750, 
                        "id": 135, 
                        "resource_url": "/uploads/plan_image_photo/resource/135/w160xh240_ffa767f2-b100-433f-b7ea-1431a2069bda.jpg", 
                        "width": 1000
                    }, 
                    "first_process": "what", 
                    "floor_area_code": 2, 
                    "id": 13, 
                    "intend_to_buy_site": false, 
                    "plan_map": {
                        "floor_area_code_for_build": {
                            "0": "50㎡未満", 
                            "1": "50㎡以上〜100㎡未満", 
                            "2": "100㎡以上〜150㎡未満", 
                            "3": "150㎡以上〜200㎡未満", 
                            "4": "200㎡以上〜300㎡未満", 
                            "5": "300㎡以上", 
                            "6": "未検討"
                        }, 
                        "intend_to_buy_site_for_build": {
                            "false": "なし", 
                            "true": "あり"
                        }, 
                        "process": {
                            "build": {
                                "details": "詳細を入力してください", 
                                "what": "何をつくりますか？", 
                                "with_whom": "どの専門家とつくりますか？"
                            }, 
                            "furniture": {
                                "details": "詳細を入力してください", 
                                "what": "何をつくりますか？", 
                                "with_whom": "どの専門家とつくりますか？"
                            }, 
                            "remodel": {
                                "details": "詳細を入力してください", 
                                "what": "何をつくりますか？", 
                                "with_whom": "どの専門家とつくりますか？"
                            }
                        }, 
                        "scale_code": {
                            "1": "build", 
                            "2": "remodel", 
                            "3": "furniture"
                        }, 
                        "scale_description": {
                            "build": "新築・リノベーション", 
                            "furniture": "暮らしのカスタマイズ", 
                            "remodel": "リフォーム"
                        }, 
                        "site_area_code_for_build": {
                            "0": "50㎡未満", 
                            "1": "50㎡以上〜100㎡未満", 
                            "2": "100㎡以上〜150㎡未満", 
                            "3": "150㎡以上〜200㎡未満", 
                            "4": "200㎡以上〜300㎡未満", 
                            "5": "300㎡以上", 
                            "6": "未検討"
                        }, 
                        "site_pref": {
                            "1": "北海道", 
                            "10": "群馬県", 
                            "11": "埼玉県", 
                            "12": "千葉県", 
                            "13": "東京都", 
                            "14": "神奈川県", 
                            "15": "新潟県", 
                            "16": "富山県", 
                            "17": "石川県", 
                            "18": "福井県", 
                            "19": "山梨県", 
                            "2": "青森県", 
                            "20": "長野県", 
                            "21": "岐阜県", 
                            "22": "静岡県", 
                            "23": "愛知県", 
                            "24": "三重県", 
                            "25": "滋賀県", 
                            "26": "京都府", 
                            "27": "大阪府", 
                            "28": "兵庫県", 
                            "29": "奈良県", 
                            "3": "岩手県", 
                            "30": "和歌山県", 
                            "31": "鳥取県", 
                            "32": "島根県", 
                            "33": "岡山県", 
                            "34": "広島県", 
                            "35": "山口県", 
                            "36": "徳島県", 
                            "37": "香川県", 
                            "38": "愛媛県", 
                            "39": "高知県", 
                            "4": "宮城県", 
                            "40": "福岡県", 
                            "41": "佐賀県", 
                            "42": "長崎県", 
                            "43": "熊本県", 
                            "44": "大分県", 
                            "45": "宮崎県", 
                            "46": "鹿児島県", 
                            "47": "沖縄県", 
                            "48": "海外", 
                            "5": "秋田県", 
                            "6": "山形県", 
                            "7": "福島県", 
                            "8": "茨城県", 
                            "9": "栃木県"
                        }, 
                        "type_code": {
                            "build": {
                                "0": "新築注文住宅", 
                                "1": "リノベーション（マンション）", 
                                "2": "リノベーション（戸建て）", 
                                "3": "集合住宅", 
                                "4": "オフィス", 
                                "5": "店舗", 
                                "6": "診療所", 
                                "7": "ビル", 
                                "8": "その他"
                            }, 
                            "furniture": {
                                "": "暮らしのカスタマイズ"
                            }, 
                            "remodel": {
                                "201": "水廻りのリフォーム", 
                                "202": "内装のリフォーム", 
                                "203": "建具のリフォーム", 
                                "204": "外装のリフォーム", 
                                "205": "増築・改築", 
                                "299": "その他"
                            }
                        }
                    }, 
                    "pro_id": 0, 
                    "scale_code": 1, 
                    "show_budget": "¥30,000,000", 
                    "show_budget_for_site": null, 
                    "show_date_for_completion": "2014年 1月 1日", 
                    "show_floor_area": "100㎡以上〜150㎡未満", 
                    "show_intend_to_buy_site": null, 
                    "show_scale": "新築・リノベーション", 
                    "show_site_area": "100㎡以上〜150㎡未満", 
                    "show_site_pref": "神奈川県", 
                    "show_type": "集合住宅", 
                    "site_addr1": "茅ヶ崎市", 
                    "site_addr2": "東海岸南", 
                    "site_addr3": "", 
                    "site_addr4": "", 
                    "site_area_code": 2, 
                    "site_pref": 14, 
                    "site_zip1": "253", 
                    "site_zip2": "0054", 
                    "status": 1, 
                    "tab_validations": {
                        "details": true, 
                        "what": true, 
                        "with_whom": true
                    }, 
                    "tags": "てすと", 
                    "type_code": 3, 
                    "updated_at": "2014-06-12 11:44:22", 
                    "updated_date": "2014年 6月12日", 
                    "updated_timestamp": 1402541062, 
                    "user_id": 102
                }, 
                "pro": {
                    "access_token": "593a57858f0f09e2f3bb96b6a607962046a30bad", 
                    "email": "test_pro1@example.com", 
                    "id": 1, 
                    "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/13/7ec83654-efd7-4b41-9f8a-276dc3e19584.jpg", 
                    "name": "都留理子建築設計スタジオ"
                }, 
                "project_members": [], 
                "published": true, 
                "review_present?": false, 
                "scale_code": 1, 
                "status": 4, 
                "timeline_started_at": null, 
                "timeline_started_timestamp": null, 
                "title": "神奈川県のnickさんの大工事タイトル", 
                "updated_at": "2014-06-12 13:52:48", 
                "updated_date": "2014年 6月12日", 
                "updated_timestamp": 1402548768, 
                "user": {
                    "access_token": "07535346d183aef302047da03643ead1e7bc1497", 
                    "email": "sir.yes.sir.maru@gmail.com", 
                    "id": 102, 
                    "image_url": "http://localhost:3000/images/fallback/default_user.png", 
                    "nickname": "nick"
                }, 
                "work_present?": false
            }
        ]
    }
}

```



#プロジェクト詳細
URL | /project/:id  
メソッド | GET  

## パラメータ
| パラメータ名  | 型 | 内容 | 必須 | 備考 |
|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | ○ | |
id | integer | プロジェクトID | | |

##レスポンス 
  ``` 
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {
        "project": {
            "building_cost": null, 
            "cancel_message": null, 
            "canceled_at": null, 
            "canceled_timestamp": null, 
            "created_at": "2014-06-03 15:21:21", 
            "created_date": "2014年 6月 3日", 
            "created_timestamp": 1401776481, 
            "id": 1, 
            "job": {
                "created_at": "2014-06-03 15:20:53", 
                "created_date": "2014年 6月 3日", 
                "created_timestamp": 1401776453, 
                "expired_at": null, 
                "expired_timestamp": null, 
                "id": 10, 
                "message": null, 
                "plan_updated_at": null, 
                "plan_updated_timestamp": null, 
                "public": false, 
                "reason_why_nobody_chosen_code": null, 
                "show_reason_why_nobody_chosen": null, 
                "status": 4, 
                "title": null, 
                "updated_at": "2014-06-03 15:21:21", 
                "updated_date": "2014年 6月 3日", 
                "updated_timestamp": 1401776481
            }, 
            "next_events": [
                {
                    "description": "", 
                    "id": 10, 
                    "name": "土地が決まりました"
                }, 
                {
                    "description": "", 
                    "id": 20, 
                    "name": "間取りが決まりました"
                }, 
                {
                    "description": "", 
                    "id": 30, 
                    "name": "地盤調査しました"
                }, 
                {
                    "description": "", 
                    "id": 40, 
                    "name": "工事請負の契約ができました"
                }, 
                {
                    "description": "", 
                    "id": 50, 
                    "name": "建築確認申請しました"
                }, 
                {
                    "description": "", 
                    "id": 60, 
                    "name": "ローン申込みをしました"
                }, 
                {
                    "description": "", 
                    "id": 70, 
                    "name": "地鎮祭をしました"
                }, 
                {
                    "description": "", 
                    "id": 80, 
                    "name": "解体工事はじまりました"
                }, 
                {
                    "description": "", 
                    "id": 90, 
                    "name": "地盤改良工事はじまりました"
                }, 
                {
                    "description": "", 
                    "id": 100, 
                    "name": "基礎工事はじまりました"
                }, 
                {
                    "description": "", 
                    "id": 101, 
                    "name": "工事はじまりました"
                }, 
                {
                    "description": "", 
                    "id": 110, 
                    "name": "上棟しました"
                }, 
                {
                    "description": "", 
                    "id": 120, 
                    "name": "サッシが入りました"
                }, 
                {
                    "description": "", 
                    "id": 130, 
                    "name": "外構が仕上がりました"
                }, 
                {
                    "description": "", 
                    "id": 140, 
                    "name": "足場が解体されました"
                }, 
                {
                    "description": "", 
                    "id": 150, 
                    "name": "工事が完了しました"
                }, 
                {
                    "description": "", 
                    "id": 160, 
                    "name": "引き渡しを受けました"
                }
            ], 
            "plan": {
                "budget": null, 
                "budget_for_site": 10000000, 
                "created_at": "2014-06-02 13:52:56", 
                "created_date": "2014年 6月 2日", 
                "created_timestamp": 1401684776, 
                "date_for_completion": "2014-12-01", 
                "details": "希望工事内容詳細ダミー1 user:1 scale:1 ¥n□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■", 
                "first_process": "what", 
                "floor_area_code": 1, 
                "id": 1, 
                "intend_to_buy_site": false, 
                "pro_id": 1, 
                "scale_code": 1, 
                "show_budget": null, 
                "show_budget_for_site": "¥100,000,000,000", 
                "show_date_for_completion": "2014年12月 1日", 
                "show_floor_area": "50㎡以上〜100㎡未満", 
                "show_intend_to_buy_site": null, 
                "show_scale": "新築・リノベーション", 
                "show_site_area": "50㎡以上〜100㎡未満", 
                "show_site_pref": "北海道", 
                "show_type": "リノベーション（マンション）", 
                "site_addr1": "敷地の市区町村", 
                "site_addr2": "敷地の町名", 
                "site_addr3": "敷地の番地", 
                "site_addr4": "敷地の建物名", 
                "site_area_code": 1, 
                "site_pref": 1, 
                "site_zip1": "000", 
                "site_zip2": "0000", 
                "status": 1, 
                "tab_validations": {
                    "details": false, 
                    "what": true, 
                    "with_whom": true
                }, 
                "tags": "タイトル", 
                "type_code": 1, 
                "updated_at": "2014-06-03 15:21:21", 
                "updated_date": "2014年 6月 3日", 
                "updated_timestamp": 1401776481, 
                "user_id": 1
            }, 
            "pro": {
                "access_token": "27a064932d33d96c0b54bdf7442d93493fb64942", 
                "email": "test_pro1@example.com", 
                "id": 1, 
                "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/13/63e5504f-6a40-483b-b96c-985287627da7.jpg", 
                "name": "都留理子建築設計スタジオ"
            }, 
            "pro_profile": {
                "addr1": "川崎市高津区", 
                "addr2": "下作延", 
                "addr3": "住所３", 
                "addr4": "住所４", 
                "birth_date": "2014-06-02", 
                "birth_date_timestamp": 1401634800, 
                "company_h": "スタジオ", 
                "company_k": "都留理子建築設計スタジオ", 
                "created_at": "2014-06-02 13:47:56", 
                "created_date": "2014年 6月 2日", 
                "created_timestamp": 1401684476, 
                "establishment_date": null, 
                "facebook": "", 
                "fax": "050-7513-5209", 
                "homepage": "http://www.ricot.com", 
                "houseco": "", 
                "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/13/63e5504f-6a40-483b-b96c-985287627da7.jpg", 
                "message": "住宅の設計は、施主が望む生活のありかたと敷地がもつポテンシャル、この2つを自然に関係づけることのできるかたちを探す作業だと思います。施主も私たちもぴたりとくる、そんなかたちを探すため、力を尽くします。", 
                "mobile_email": "test@docomo.ne.jp", 
                "mobile_phone": "000-0000-0000", 
                "organization": "", 
                "post_to_facebook": false, 
                "post_to_twitter": false, 
                "pref": 14, 
                "pro_id": 1, 
                "pro_license": null, 
                "qualification_image": "", 
                "representative_name": "代表者名", 
                "representative_name_h": "だいひょうしゃめい", 
                "sex": "1", 
                "show_address": "神奈川県川崎市高津区下作延", 
                "show_address_short": "神奈川県川崎市高津区", 
                "show_appreciation_like_count": 0, 
                "show_birth_date": "2014年06月02日", 
                "show_establishment_date": null, 
                "show_pref": "神奈川県", 
                "show_representative_name": null, 
                "show_sex": "女性", 
                "staff_name": "スタッフ名", 
                "staff_name_h": "すたっふめい", 
                "tel": "044-272-6932", 
                "twitter": "", 
                "updated_at": "2014-06-02 13:47:56", 
                "updated_date": "2014年 6月 2日", 
                "updated_timestamp": 1401684476, 
                "zip1": "213", 
                "zip2": "0033"
            }, 
            "project_members": [], 
            "proposal": {
                "accept_checklist": {
                    "1": "この工事の施工や設計行為を行うにあたり、必要な資格や許認可を有しています", 
                    "2": "この工事の施工や設計行為を行うにあたり、必要なスキルや能力を有しています"
                }, 
                "cancel_message": null, 
                "cancel_title": null, 
                "contract_type_option": {
                    "その他の契約": 3, 
                    "工事請負契約": 1, 
                    "設計監理委託契約": 2
                }, 
                "created_at": "2014-06-03 15:20:54", 
                "created_date": "2014年 6月 3日", 
                "created_timestamp": 1401776454, 
                "days_estimate_code": null, 
                "determinate_message": null, 
                "determinated_at": null, 
                "determinated_timestamp": null, 
                "end_date": null, 
                "id": 28, 
                "message": null, 
                "nominate_message": "依頼メッセージ", 
                "nominated_at": "2014-06-03T15:20:53+09:00", 
                "nominated_timestamp": 1401776453, 
                "offer_price": null, 
                "pre_offer_price": null, 
                "response_message": "ああああ", 
                "responsed_at": "2014-06-03T15:21:21+09:00", 
                "responsed_timestamp": 1401776481, 
                "scale_checklist": null, 
                "show_contract_type": null, 
                "show_days_estimate": null, 
                "show_end_date": null, 
                "show_offer_price": null, 
                "show_pre_offer_price": "", 
                "show_start_date": null, 
                "start_date": null, 
                "status": 6, 
                "status_pro_description": "受注", 
                "status_user_description": "受注", 
                "title": null, 
                "updated_at": "2014-06-03 15:21:21", 
                "updated_date": "2014年 6月 3日", 
                "updated_timestamp": 1401776481
            }, 
            "published": true, 
            "scale_code": 1, 
            "status": 3, 
            "timeline_started_at": null, 
            "timeline_started_timestamp": null, 
            "title": "東京都のsumika-demo1さんの", 
            "updated_at": "2014-06-03 15:21:35", 
            "updated_date": "2014年 6月 3日", 
            "updated_timestamp": 1401776495, 
            "user": {
                "access_token": "178f0789faa6277c1863262e41c2dbd6551325c2", 
                "email": "test_user1@example.com", 
                "id": 1, 
                "image_url": "http://localhost:3000/images/fallback/default_user.png", 
                "nickname": "sumika-demo1"
            }, 
            "user_profile": {
                "addr1": "新宿区", 
                "addr2": "四谷", 
                "addr3": "住所３", 
                "addr4": "住所４", 
                "annual_income": "1000万円～1200万円", 
                "birth_date": "1980-01-10", 
                "birth_date_timestamp": 316278000, 
                "created_at": "2014-06-02 13:47:31", 
                "created_date": "2014年 6月 2日", 
                "created_timestamp": 1401684451, 
                "facebook": "", 
                "family": "単身(子供なし)", 
                "homepage": "", 
                "house_type": "持ち家（二世帯）", 
                "image_url": "http://localhost:3000/images/fallback/default_user.png", 
                "job": "経営者・管理職", 
                "mobile_email": "test@docomo.co.jp", 
                "mobile_phone": "000-0000-0000", 
                "name_h1": "たなか", 
                "name_h2": "いちろう", 
                "name_k1": "田中", 
                "name_k2": "一郎", 
                "nickname": "sumika-demo1", 
                "onboard_tour_completed_at": null, 
                "post_to_facebook": true, 
                "post_to_twitter": false, 
                "pref": "東京都", 
                "sex": "男性", 
                "show_birth_date": "1980年01月10日", 
                "show_birth_year": "1980年", 
                "tel": "03-0000-0000", 
                "tickets": 9, 
                "twitter": "", 
                "updated_at": "2014-06-03 13:18:20", 
                "updated_date": "2014年 6月 3日", 
                "updated_timestamp": 1401769100, 
                "user_id": 1, 
                "valid_questionnaires_count": 0, 
                "valid_seek_advices_count": 0, 
                "zip1": "160", 
                "zip2": "0"
            }
        }
    }
}
  ```

#要望シート登録
  URL | /plans  
  メソッド | POST  

## パラメータ
| パラメータ名  | 型 | 内容 | 必須 | 備考 |
|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | ○ | |
plan[tags] | string | タグ | ○ | |
plan[PlanImagePhoto][create][urls] | string | イメージ写真(BING url) | ○ | 配列で渡してください(小工事のみ)|
plan[PlanImagePhoto][create][files] |string | イメージ写真 | ○ | 配列で渡してください(小工事のみ)|
plan[PlanPresentPhoto][create][files] | string | 
plan[pro_id] | integer | 専門家アクセストークン | ○
plan[scale_code] | integer | 工事規模 | ○ |     大工事 => '1', 中工事 => '2', 小工事 => '3'


##レスポンス
```
  {
      "meta": {
          "code": 0, 
          "message": null
      }, 
      "response": {
          "id": 11
      }
  }
```


#要望シート一覧

  URL |
  メソッド |
## パラメータ
| パラメータ名  | 型 | 内容 | 必須 | 備考 |
|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | ○ | |
id | integer | 要望 | | in_progress：進行中のプロジェクト past：過去のプロジェクト パラメータを送らない場合は全てのプロジェクト |
plan| string | | |1：大 2：中 3：小 パラメータを送らない場合は全ての要望|

#要望シート詳細
## パラメータ
| パラメータ名  | 型 | 内容 | 必須 | 備考 |
|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | ○ | |
id | integer | 要望ID | ○ | |
plan | string | 要望 | ○ | |
pro | string | | | |

##レスポンス
```
{
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {
        "image_photos": [
            {
                "height": 225, 
                "id": 134, 
                "resource_url": "/uploads/plan_image_photo/resource/134/square_cba74996-9c9f-4521-9831-5a0705926ebe.jpg", 
                "width": 300
            }, 
            {
                "height": 239, 
                "id": 135, 
                "resource_url": "/uploads/plan_image_photo/resource/135/square_1463aba6-ac50-4762-9141-706256d19deb.jpg", 
                "width": 300
            }
        ], 
        "plan": {
            "budget": 1, 
            "budget_for_site": null, 
            "created_at": "2014-06-07 18:27:42", 
            "created_date": "2014年 6月 7日", 
            "created_timestamp": 1402133262, 
            "date_for_completion": "2014-01-01", 
            "details": "aaaa", 
            "first_image_photo": {
                "height": 225, 
                "id": 134, 
                "resource_url": "/uploads/plan_image_photo/resource/134/square_cba74996-9c9f-4521-9831-5a0705926ebe.jpg", 
                "width": 300
            }, 
            "first_process": "what", 
            "floor_area_code": null, 
            "id": 19, 
            "intend_to_buy_site": null, 
            "pro_id": 1, 
            "scale_code": 3, 
            "show_budget": "¥10,000", 
            "show_budget_for_site": null, 
            "show_date_for_completion": "2014年 1月 1日", 
            "show_floor_area": null, 
            "show_intend_to_buy_site": null, 
            "show_scale": "暮らしのカスタマイズ", 
            "show_site_area": null, 
            "show_site_pref": "東京都", 
            "show_type": null, 
            "site_addr1": "新宿区", 
            "site_addr2": "四谷", 
            "site_addr3": "住所３", 
            "site_addr4": "住所４", 
            "site_area_code": null, 
            "site_pref": 13, 
            "site_zip1": "253", 
            "site_zip2": "0054", 
            "status": 0, 
            "tab_validations": {
                "details": true, 
                "what": true, 
                "with_whom": true
            }, 
            "tags": "北欧", 
            "type_code": null, 
            "updated_at": "2014-06-07 18:28:25", 
            "updated_date": "2014年 6月 7日", 
            "updated_timastamp": 1402133305, 
            "user_id": 1
        }, 
        "present_photos": [], 
        "pro": {
            "access_token": "27a064932d33d96c0b54bdf7442d93493fb64942", 
            "email": "test_pro1@example.com", 
            "id": 1, 
            "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/13/63e5504f-6a40-483b-b96c-985287627da7.jpg", 
            "name": "都留理子建築設計スタジオ"
        }
    }
}
```

#要望シート更新
  URL | /plans/:id  
  メソッド | POST  
## パラメータ
| パラメータ名  | 型 | 内容 | 必須 | 備考 |
|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
id | integer | 要望ID | | |
process | string | プロセス | | |
context | string | どの画面か（バリデートを行うのに必要） | ○（小工事のみ） |     画像アップロード画面 => '1', 〜画面 => '2', 〜画面 => '3'|
plan[PlanImagePhoto][create][bing_urls] | string | イメージ写真(BING url) | | 配列で渡してください (小工事のみ) |
plann[PlanImagePhoto][create][files] | string | イメージ写真 | | 配列で渡してください (小工事のみ) |
plann[PlanPresentPhoto][create][files] | string | 現状写真 | | 配列で渡してください (小工事のみ) |
plan[PlanImagePhoto][destroy][resource_ids] or plan[PlanPresentPhoto][destroy][resource_ids] | string | 削除写真 | | 配列で渡してください |

##レスポンス
```
{
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {}
}
```


#要望シート削除
  URL | /plans/:id  
  メソッド | DELETE  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
id | integer | 要望ID | | |
process | string | 要望ID | | |
plan | string | イメージ写真(BING url) | | 配列で渡してください (小工事のみ) |


##レスポンス
```
  {
      "meta": {
          "code": 0, 
          "message": null
      }, 
      "response": {}
  }
```


#要望更新項目取得
URL | /plans/:id/edit
メソッド | PUT
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
id | integer | 要望ID | | |
plan | srting | 要望 | | |

##レスポンス

```
{   
    "meta": {   
        "code": 0,    
        "message": null   
    },    
    "response": {   
        "image_photos": [],     
        "plan": {   
            "budget_code": 1,     
            "budget_for_site_code": 1,    
            "created_at": "2014-05-15 16:55:01",    
            "created_date": "2014年 5月15日",    
            "created_timestamp": 1400140501,    
            "date_for_completion": "2014-12-01",    
            "details": "希望工事内容詳細ダミー1 user:1 scale:1 ¥n□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■",    
            "first_process": "image_photos",    
            "floor_area_code": 1,     
            "id": 1,    
            "intend_to_buy_site": false,    
            "pro_id": 2,    
            "scale_code": 1,    
            "show_budget": "1000万円以上〜1500万円未満",     
            "show_budget_for_site": "1000万円以上〜1500万円未満",    
            "show_date_for_completion": "2014年12月 1日",    
            "show_floor_area": "50㎡以上〜100㎡未満",    
            "show_intend_to_buy_site": "なし",    
            "show_scale": "大工事（新築・リノベーション）",    
            "show_site_area": "50㎡以上〜100㎡未満",     
            "show_site_pref": "北海道",    
            "show_type": "リノベーション（マンション）",    
            "site_addr1": "敷地の市区町村",    
            "site_addr2": "敷地の町名",    
            "site_addr3": "敷地の番地",    
            "site_addr4": "敷地の建物名",     
            "site_area_code": 1,    
            "site_pref": 1,     
            "site_zip1": "000",     
            "site_zip2": "0000",    
            "tab_validations": {    
                "image_photos": true,     
                "what": true,     
                "with_whom": true   
            },    
            "tags": "タイトル",     
            "type_code": 1,     
            "updated_at": "2014-05-20 19:36:02",    
            "updated_date": "2014年 5月20日",    
            "updated_timastamp": 1400582162,    
            "user_id": 1    
        },    
        "plan_map": {   
            "budget_code": {    
                "build": {    
                    "0": "1000万円未満",    
                    "1": "1000万円以上〜1500万円未満",     
                    "10": "3500万円以上〜4000万円未満",    
                    "2": "1500万円以上〜2000万円未満",     
                    "3": "2000万円以上〜2500万円未満",     
                    "4": "2500万円以上〜3000万円未満",     
                    "5": "3000万円以上〜3500万円未満",     
                    "6": "4000万円以上〜4500万円未満",     
                    "7": "4500万円以上〜5000万円未満",     
                    "8": "5000万円以上",    
                    "9": "未検討"    
                },    
                "furniture": {    
                    "100": "10万円未満",    
                    "101": "10万円以上〜15万円未満",     
                    "102": "15万円以上〜20万円未満",     
                    "103": "20万円以上〜25万円未満",     
                    "104": "25万円以上〜30万円未満",     
                    "105": "30万円以上〜35万円未満",     
                    "106": "35万円以上〜40万円未満",     
                    "107": "40万円以上〜45万円未満",     
                    "108": "45万円以上〜50万円未満",     
                    "199": "未検討"    
                },    
                "remodel": {    
                    "200": "100万円未満",     
                    "201": "100万円以上〜150万円未満",     
                    "202": "150万円以上〜200万円未満",     
                    "203": "200万円以上〜250万円未満",     
                    "204": "250万円以上〜300万円未満",     
                    "205": "300万円以上〜350万円未満",     
                    "206": "350万円以上〜400万円未満",     
                    "207": "400万円以上〜450万円未満",     
                    "208": "450万円以上〜500万円未満",     
                    "209": "500万円以上",     
                    "299": "未検討"    
                }   
            },    
            "budget_for_site_code_for_build": {   
                "0": "1000万円未満",    
                "1": "1000万円以上〜1500万円未満",     
                "10": "3500万円以上〜4000万円未満",    
                "2": "1500万円以上〜2000万円未満",     
                "3": "2000万円以上〜2500万円未満",     
                "4": "2500万円以上〜3000万円未満",     
                "5": "3000万円以上〜3500万円未満",     
                "6": "4000万円以上〜4500万円未満",     
                "7": "4500万円以上〜5000万円未満",     
                "8": "5000万円以上",    
                "9": "未検討"    
            },    
            "floor_area_code_for_build": {    
                "0": "50㎡未満",     
                "1": "50㎡以上〜100㎡未満",    
                "2": "100㎡以上〜150㎡未満",     
                "3": "150㎡以上〜200㎡未満",     
                "4": "200㎡以上〜300㎡未満",     
                "5": "300㎡以上",    
                "6": "未検討"    
            },    
            "intend_to_buy_site_for_build": {   
                "false": "なし",    
                "true": "あり"    
            },    
            "process": {    
                "build": {    
                    "image_photos": "イメージ写真",     
                    "what": "なにを？",     
                    "with_whom": "だれと？"   
                },    
                "furniture": {    
                    "image_photos": "イメージ写真",     
                    "what": "なにを？",     
                    "with_whom": "だれと？"   
                },    
                "remodel": {    
                    "image_photos": "イメージ写真",     
                    "what": "なにを？",     
                    "with_whom": "だれと？"   
                }   
            },    
            "scale_code": {   
                "1": "build",     
                "2": "remodel",     
                "3": "furniture"    
            },    
            "scale_description": {    
                "build": "大工事（新築・リノベーション）",     
                "furniture": "小工事（家具）",     
                "remodel": "中工事（リフォーム）"   
            },    
            "site_area_code_for_build": {   
                "0": "50㎡未満",     
                "1": "50㎡以上〜100㎡未満",    
                "2": "100㎡以上〜150㎡未満",     
                "3": "150㎡以上〜200㎡未満",     
                "4": "200㎡以上〜300㎡未満",     
                "5": "300㎡以上",    
                "6": "未検討"    
            },    
            "site_pref": {    
                "1": "北海道",     
                "10": "群馬県",    
                "11": "埼玉県",    
                "12": "千葉県",    
                "13": "東京都",    
                "14": "神奈川県",     
                "15": "新潟県",    
                "16": "富山県",    
                "17": "石川県",    
                "18": "福井県",    
                "19": "山梨県",    
                "2": "青森県",     
                "20": "長野県",    
                "21": "岐阜県",    
                "22": "静岡県",    
                "23": "愛知県",    
                "24": "三重県",    
                "25": "滋賀県",    
                "26": "京都府",    
                "27": "大阪府",    
                "28": "兵庫県",    
                "29": "奈良県",    
                "3": "岩手県",     
                "30": "和歌山県",     
                "31": "鳥取県",    
                "32": "島根県",    
                "33": "岡山県",    
                "34": "広島県",    
                "35": "山口県",    
                "36": "徳島県",    
                "37": "香川県",    
                "38": "愛媛県",    
                "39": "高知県",    
                "4": "宮城県",     
                "40": "福岡県",    
                "41": "佐賀県",    
                "42": "長崎県",    
                "43": "熊本県",    
                "44": "大分県",    
                "45": "宮崎県",    
                "46": "鹿児島県",     
                "47": "沖縄県",    
                "48": "海外",     
                "5": "秋田県",     
                "6": "山形県",     
                "7": "福島県",     
                "8": "茨城県",     
                "9": "栃木県"    
            },    
            "type_code": {    
                "build": {    
                    "0": "新築注文住宅",    
                    "1": "リノベーション（マンション）",    
                    "2": "リノベーション（戸建て）",    
                    "3": "集合住宅",    
                    "4": "オフィス",    
                    "5": "店舗",    
                    "6": "診療所",     
                    "7": "ビル",    
                    "8": "未検討"    
                },    
                "furniture": null,    
                "remodel": {    
                    "200": "内装のリフォーム",    
                    "201": "建具のリフォーム",    
                    "202": "外装のリフォーム",    
                    "203": "水廻りのリフォーム",     
                    "204": "増築・改築",     
                    "299": "その他"    
                }   
            }   
        },    
        "present_photos": [],     
        "pro": {    
            "access_token": "cb467f4e7c88fcc9c0747854257ee6e3eaee6442",     
            "email": "test_pro2@example.com",     
            "id": 2,    
            "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/38/4380f74a-7cc8-4ae8-893b-915395ed761e.jpg",     
            "name": "荒谷省午建築研究所"   
        }   
    }   
}   
```

#ジョブ一覧
  URL | /jobs  
  METHOD | GET  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
jobs | string | ジョブ | | |
plans | integer | 要望 | | |
condition | string | 条件 | | 進行中のジョブ→in_progress 過去のジョブ→past 全て→パラメータ無し conditionとtargetは併用しても意味無し　例）taget = others condition = pastを指定しても過去の他の募集にはならない|
target | string | 対象 | | 全てのユーザothers
自分　パラメータ無し |

##レスポンス
```
{
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {
        "jobs": [
            {
                "created_at": "2014-06-02 13:52:57", 
                "created_date": "2014年 6月 2日", 
                "created_timestamp": 1401684777, 
                "expired_at": "2014-06-11T13:52:57+09:00", 
                "expired_timastamp": 1402462377, 
                "id": 9, 
                "message": "ジョブメッセージダミー9 plan:9 ¥n□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■", 
                "plan": {
                    "budget": 100000, 
                    "budget_for_site": 10000000, 
                    "created_at": "2014-06-02 13:52:56", 
                    "created_date": "2014年 6月 2日", 
                    "created_timestamp": 1401684776, 
                    "date_for_completion": "2014-12-01", 
                    "details": "希望工事内容詳細ダミー9 user:3 scale:3 ¥n□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■", 
                    "first_process": "what", 
                    "floor_area_code": null, 
                    "id": 9, 
                    "intend_to_buy_site": false, 
                    "pro_id": null, 
                    "scale_code": 3, 
                    "show_budget": "100,000", 
                    "show_budget_for_site": "10,000,000", 
                    "show_date_for_completion": "2014年12月 1日", 
                    "show_floor_area": null, 
                    "show_intend_to_buy_site": "なし", 
                    "show_scale": "暮らしのカスタマイズ", 
                    "show_site_area": null, 
                    "show_site_pref": "栃木県", 
                    "show_type": null, 
                    "site_addr1": "敷地の市区町村", 
                    "site_addr2": "敷地の町名", 
                    "site_addr3": "敷地の番地", 
                    "site_addr4": "敷地の建物名", 
                    "site_area_code": null, 
                    "site_pref": 9, 
                    "site_zip1": "000", 
                    "site_zip2": "0000", 
                    "status": 0, 
                    "tab_validations": {
                        "details": true, 
                        "what": false, 
                        "with_whom": false
                    }, 
                    "tags": "タイトル", 
                    "type_code": null, 
                    "updated_at": "2014-06-02 13:52:57", 
                    "updated_date": "2014年 6月 2日", 
                    "updated_timastamp": 1401684777, 
                    "user_id": 3
                }, 
                "plan_updated_at": "2014-06-02T13:47:29+09:00", 
                "plan_updated_timastamp": 1401684449, 
                "proposals": [
                    {
                        "cancel_message": "辞退メッセージ", 
                        "cancel_title": "辞退タイトル", 
                        "created_at": "2014-06-02 13:52:58", 
                        "created_date": "2014年 6月 2日", 
                        "created_timestamp": 1401684778, 
                        "days_estimate_code": 1, 
                        "determinate_message": "本依頼されたときのユーザーからのメッセージ", 
                        "determinated_at": "2014-06-02T13:47:29+09:00", 
                        "determinated_timastamp": 1401684449, 
                        "end_date": "2014-04-21", 
                        "id": 25, 
                        "message": "応募ダミーメッセージ25 job:9 pro:1 ¥n□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■", 
                        "nominate_message": "仮発注されたときのユーザーからのメッセージ", 
                        "nominated_at": "2014-06-02T13:47:29+09:00", 
                        "nominated_timastamp": 1401684449, 
                        "offer_price": 100000, 
                        "pre_offer_price": 100000, 
                        "pro": {
                            "access_token": "27a064932d33d96c0b54bdf7442d93493fb64942", 
                            "email": "test_pro1@example.com", 
                            "id": 1, 
                            "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/13/63e5504f-6a40-483b-b96c-985287627da7.jpg", 
                            "name": "都留理子建築設計スタジオ"
                        }, 
                        "show_days_estimate": "1日以内", 
                        "show_end_date": "2014年 4月21日 (月)", 
                        "show_start_date": "2014年 4月21日 (月)", 
                        "start_date": "2014-04-21", 
                        "status": -1, 
                        "status_pro_description": null, 
                        "status_user_description": null, 
                        "title": "応募ダミータイトル25 □□□□●□□□□■", 
                        "updated_at": "2014-06-02 13:52:58", 
                        "updated_date": "2014年 6月 2日", 
                        "updated_timastamp": 1401684778
                    }, 
                    {
                        "cancel_message": "辞退メッセージ", 
                        "cancel_title": "辞退タイトル", 
                        "created_at": "2014-06-02 13:52:58", 
                        "created_date": "2014年 6月 2日", 
                        "created_timestamp": 1401684778, 
                        "days_estimate_code": 1, 
                        "determinate_message": "本依頼されたときのユーザーからのメッセージ", 
                        "determinated_at": "2014-06-02T13:47:29+09:00", 
                        "determinated_timastamp": 1401684449, 
                        "end_date": "2014-04-21", 
                        "id": 26, 
                        "message": "応募ダミーメッセージ26 job:9 pro:2 ¥n□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■", 
                        "nominate_message": "仮発注されたときのユーザーからのメッセージ", 
                        "nominated_at": "2014-06-02T13:47:29+09:00", 
                        "nominated_timastamp": 1401684449, 
                        "offer_price": 100000, 
                        "pre_offer_price": 100000, 
                        "pro": {
                            "access_token": "6ecd23b02efcd22968c8430fe4a0c8def18d2bd5", 
                            "email": "test_pro2@example.com", 
                            "id": 2, 
                            "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/38/56772b95-d03a-499f-818a-7a21ae99bf09.jpg", 
                            "name": "荒谷省午建築研究所"
                        }, 
                        "show_days_estimate": "1日以内", 
                        "show_end_date": "2014年 4月21日 (月)", 
                        "show_start_date": "2014年 4月21日 (月)", 
                        "start_date": "2014-04-21", 
                        "status": -1, 
                        "status_pro_description": null, 
                        "status_user_description": null, 
                        "title": "応募ダミータイトル26 □□□□●□□□□■", 
                        "updated_at": "2014-06-02 13:52:58", 
                        "updated_date": "2014年 6月 2日", 
                        "updated_timastamp": 1401684778
                    }, 
                ], 
                "public": true, 
                "reason_why_nobody_chosen_code": null, 
                "status": 1, 
                "title": "ジョブタイトルダミー9 □□□□●□□□□■", 
                "updated_at": "2014-06-02 13:52:57", 
                "updated_date": "2014年 6月 2日", 
                "updated_timastamp": 1401684777
            }] 
}
```

#ジョブ登録
  URL | /jobs  
  メソッド | POST  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
job | string | ジョブ | | |
job[plan_id] | integer | プランID | ○ | |
job[title] | string | タイトル | ○ | |
job[expired_at] | string | 応募期限 | ○ | yyyy-mm-dd 00:00:00 |
##レスポンス


#ジョブ詳細
  URL | /jobs/:id  
  メソッド | GET
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
id | integer | ジョブID | | |
job | string | ジョブ | | |
plan | string | 要望 | | |
proposals | string | 応募 | | |
pros | string | 専門家認証情報 | | |
pro_profiles | string | 専門家プロファイル | | |
job_postscripts | string | 追記メッセージ | | |
##レスポンス
 ```
{
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {
        "job": {
            "created_at": "2014-06-02 13:52:56", 
            "created_date": "2014年 6月 2日", 
            "created_timestamp": 1401684776, 
            "expired_at": "2014-06-03T13:52:56+09:00", 
            "expired_timastamp": 1401771176, 
            "id": 1, 
            "job_postscripts": [
                {
                    "created_at": "2014-06-04 21:07:58", 
                    "created_date": "2014年 6月 4日", 
                    "created_timestamp": 1401883678, 
                    "id": 2, 
                    "message": "test2", 
                    "updated_at": "2014-06-04 21:07:58", 
                    "updated_date": "2014年 6月 4日", 
                    "updated_timastamp": 1401883678
                }, 
                {
                    "created_at": "2014-06-04 21:07:52", 
                    "created_date": "2014年 6月 4日", 
                    "created_timestamp": 1401883672, 
                    "id": 1, 
                    "message": "test", 
                    "updated_at": "2014-06-04 21:07:52", 
                    "updated_date": "2014年 6月 4日", 
                    "updated_timastamp": 1401883672
                }
            ], 
            "message": "ジョブメッセージダミー1 plan:1 ¥n□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■", 
            "plan": {
                "budget": 100000, 
                "budget_for_site": 10000000, 
                "created_at": "2014-06-02 13:52:56", 
                "created_date": "2014年 6月 2日", 
                "created_timestamp": 1401684776, 
                "date_for_completion": "2014-12-01", 
                "details": "希望工事内容詳細ダミー1 user:1 scale:1 ¥n□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■", 
                "first_process": "what", 
                "floor_area_code": 1, 
                "id": 1, 
                "intend_to_buy_site": false, 
                "pro_id": 1, 
                "scale_code": 1, 
                "show_budget": "100,000", 
                "show_budget_for_site": "10,000,000", 
                "show_date_for_completion": "2014年12月 1日", 
                "show_floor_area": "50㎡以上〜100㎡未満", 
                "show_intend_to_buy_site": "なし", 
                "show_scale": "新築・リノベーション", 
                "show_site_area": "50㎡以上〜100㎡未満", 
                "show_site_pref": "北海道", 
                "show_type": "リノベーション（マンション）", 
                "site_addr1": "敷地の市区町村", 
                "site_addr2": "敷地の町名", 
                "site_addr3": "敷地の番地", 
                "site_addr4": "敷地の建物名", 
                "site_area_code": 1, 
                "site_pref": 1, 
                "site_zip1": "000", 
                "site_zip2": "0000", 
                "status": 1, 
                "tab_validations": {
                    "details": true, 
                    "what": true, 
                    "with_whom": true
                }, 
                "tags": "タイトル", 
                "type_code": 1, 
                "updated_at": "2014-06-03 15:21:21", 
                "updated_date": "2014年 6月 3日", 
                "updated_timastamp": 1401776481, 
                "user_id": 1
            }, 
            "plan_updated_at": "2014-06-02T13:47:29+09:00", 
            "plan_updated_timastamp": 1401684449, 
            "proposals": [
                {
                    "cancel_message": "辞退メッセージ", 
                    "cancel_title": "辞退タイトル", 
                    "created_at": "2014-06-02 13:52:57", 
                    "created_date": "2014年 6月 2日", 
                    "created_timestamp": 1401684777, 
                    "days_estimate_code": 1, 
                    "determinate_message": "本依頼されたときのユーザーからのメッセージ", 
                    "determinated_at": "2014-06-02T13:47:29+09:00", 
                    "determinated_timastamp": 1401684449, 
                    "end_date": "2014-04-21", 
                    "id": 1, 
                    "message": "応募ダミーメッセージ1 job:1 pro:1 ¥n□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■", 
                    "nominate_message": "仮発注されたときのユーザーからのメッセージ", 
                    "nominated_at": "2014-06-02T13:47:29+09:00", 
                    "nominated_timastamp": 1401684449, 
                    "offer_price": 100000, 
                    "pre_offer_price": 100000, 
                    "pro": {
                        "access_token": "27a064932d33d96c0b54bdf7442d93493fb64942", 
                        "email": "test_pro1@example.com", 
                        "id": 1, 
                        "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/13/63e5504f-6a40-483b-b96c-985287627da7.jpg", 
                        "name": "都留理子建築設計スタジオ"
                    }, 
                    "pro_profile": {
                        "addr1": "川崎市高津区", 
                        "addr2": "下作延", 
                        "addr3": "住所３", 
                        "addr4": "住所４", 
                        "birth_date": "2014-06-02", 
                        "birth_date_timestamp": 1401634800, 
                        "company_h": "スタジオ", 
                        "company_k": "都留理子建築設計スタジオ", 
                        "created_at": "2014-06-02 13:47:56", 
                        "created_date": "2014年 6月 2日", 
                        "created_timestamp": 1401684476, 
                        "establishment_date": null, 
                        "facebook": "", 
                        "fax": "050-7513-5209", 
                        "homepage": "http://www.ricot.com", 
                        "houseco": "", 
                        "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/13/63e5504f-6a40-483b-b96c-985287627da7.jpg", 
                        "message": "住宅の設計は、施主が望む生活のありかたと敷地がもつポテンシャル、この2つを自然に関係づけることのできるかたちを探す作業だと思います。施主も私たちもぴたりとくる、そんなかたちを探すため、力を尽くします。", 
                        "mobile_email": "test@docomo.ne.jp", 
                        "mobile_phone": "000-0000-0000", 
                        "organization": "", 
                        "post_to_facebook": false, 
                        "post_to_twitter": false, 
                        "pref": 14, 
                        "pro_id": 1, 
                        "pro_license": null, 
                        "qualification_image": "", 
                        "representative_name": "代表者名", 
                        "representative_name_h": "だいひょうしゃめい", 
                        "sex": "1", 
                        "show_address": "神奈川県川崎市高津区下作延", 
                        "show_address_short": "神奈川県川崎市高津区", 
                        "show_appreciation_like_count": 0, 
                        "show_birth_date": "2014年06月02日", 
                        "show_establishment_date": null, 
                        "show_pref": "神奈川県", 
                        "show_representative_name": null, 
                        "show_sex": "女性", 
                        "staff_name": "スタッフ名", 
                        "staff_name_h": "すたっふめい", 
                        "tel": "044-272-6932", 
                        "twitter": "", 
                        "updated_at": "2014-06-02 13:47:56", 
                        "updated_date": "2014年 6月 2日", 
                        "updated_timastamp": 1401684476, 
                        "zip1": "213", 
                        "zip2": "0033"
                    }, 
                    "show_days_estimate": "1日以内", 
                    "show_end_date": "2014年 4月21日 (月)", 
                    "show_start_date": "2014年 4月21日 (月)", 
                    "start_date": "2014-04-21", 
                    "status": -1, 
                    "status_pro_description": null, 
                    "status_user_description": null, 
                    "title": "応募ダミータイトル1 □□□□●□□□□■", 
                    "updated_at": "2014-06-02 13:52:57", 
                    "updated_date": "2014年 6月 2日", 
                    "updated_timastamp": 1401684777
                }
            ]
        }
}
```

#ジョブ更新
  URL | /jobs/:id  
  メソッド | PUT  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
id | integer | 応募ID | | |
job[title] | string | ジョブ | | |
job[message] | string | ジョブ | | |
job[expired_at] | string | ジョブ | | |
##レスポンス



#仮発注
  URL | /proposals/:id/temporary_nominate  
  メソッド | PUT  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
id | integer | 応募ID | | |
nominate_message | string | 仮発注メッセージ | | |
##レスポンス

#ジョブ更新項目取得
  URL /jobs/:id/edit  
  METHOD PUT  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
id | integer | | | |
not_nominate_reason_map | string | 誰も仮発注しない理由 | | |
job | string | ジョブ | | |
##レスポンス
```
{
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {
        "job_map": {
            "reason_why_nobody_chosen_code": {
                "0": "選定しなかった理由１", 
                "1": "選定しなかった理由２", 
                "2": "選定しなかった理由３"
            }
        }
    }
}
```


#誰も発注しない
  URL /jobs/:id/nonnominate  
  METHOD PUT  
  ※先にジョブ更新項目取得APIを呼びreason_why_nobody_chosen_codeの定義を取得しておく必要あり  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
id | integer | 応募ID | | |
reason_why_nobody_chosen_code | string | 誰も仮発注しない理由 | | |

##レスポンス
※状態を不調状態に更新
※どの専門家も選ばない場合のステータスが欲しい。（フローだと不調になっている


#応募一覧
  URL /jobs/:job_id/proposals  
  METHOD GET  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
id | integer | ジョブID | | |
proposals | string | 応募 | | |
pros | string | 専門家認証情報 | | |

##レスポンス
```
{
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {
        "proposals": [
            {
                "cancel_message": "辞退メッセージ", 
                "cancel_title": "辞退タイトル", 
                "created_at": "2014-04-25 18:19:09", 
                "created_date": "2014年 4月25日", 
                "created_timestamp": 1398417549, 
                "days_estimate_code": 1, 
                "determinate_message": "本依頼されたときのユーザーからのメッセージ", 
                "determinated_at": "2014-04-25T18:19:08+09:00", 
                "determinated_timastamp": 1398417548, 
                "end_date": "2014-04-21", 
                "id": 4, 
                "message": "応募ダミーメッセージ3 job:1 pro:3 ¥n□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■", 
                "nominate_message": "", 
                "nominated_at": "2014-04-25T18:19:08+09:00", 
                "nominated_timastamp": 1398417548, 
                "offer_price": 100000, 
                "pre_offer_price": 100000, 
                "pro": {
                    "access_token": "2a9fe4f2547d65a0e433c12227dbdc3c5fc1d69f", 
                    "email": "test_pro3@example.com", 
                    "id": 3, 
                    "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/43/70881f27-d0ae-48c6-9a66-49149102deab.jpg", 
                    "name": "東島 鋭建築設計工房"
                }, 
                "start_date": "2014-04-21", 
                "status": 0, 
                "title": "応募ダミータイトル3 □□□□●□□□□■", 
                "updated_at": "2014-04-25 18:19:09", 
                "updated_date": "2014年 4月25日", 
                "updated_timastamp": 1398417549
            }]
    }
}
```

#応募詳細
  URL /proposals/:id  
  METHOD GET  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
id | integer | 応募ID | | |
proposals | string | 応募 | | |
proposal | string | 応募 | | |
pro | string | 応募 | | |
pro_profile | string | 応募 | | |
proposal_chats | string | 応募 | | |
##レスポンス
```
{
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {
        "proposal": {
            "cancel_message": "辞退メッセージ", 
            "cancel_title": "辞退タイトル", 
            "created_at": "2014-05-15 16:55:01", 
            "created_date": "2014年 5月15日", 
            "created_timestamp": 1400140501, 
            "days_estimate_code": 1, 
            "determinate_message": "本依頼されたときのユーザーからのメッセージ", 
            "determinated_at": "2014-05-15T16:49:40+09:00", 
            "determinated_timastamp": 1400140180, 
            "end_date": "2014-04-21", 
            "id": 1, 
            "message": "応募ダミーメッセージ1 job:1 pro:1 ¥n□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■", 
            "nominate_message": "仮発注されたときのユーザーからのメッセージ", 
            "nominated_at": "2014-05-15T16:49:40+09:00", 
            "nominated_timastamp": 1400140180, 
            "offer_price": 100000, 
            "pre_offer_price": 100000, 
            "pro": {
                "access_token": "52c52174b323d9bd560686a25994e9261355ef7d", 
                "email": "test_pro1@example.com", 
                "id": 1, 
                "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/13/d4dd7c4a-8c96-4169-8209-db2c628b8918.jpg", 
                "name": "都留理子建築設計スタジオ"
            }, 
            "pro_profile": {
                "addr1": "川崎市高津区", 
                "addr2": "下作延", 
                "addr3": "住所３", 
                "addr4": "住所４", 
                "birth_date": "2014-05-15", 
                "birth_date_timestamp": 1400079600, 
                "company_h": "スタジオ", 
                "company_k": "都留理子建築設計スタジオ", 
                "created_at": "2014-05-15 16:50:06", 
                "created_date": "2014年 5月15日", 
                "created_timestamp": 1400140206, 
                "establishment_date": null, 
                "facebook": "", 
                "fax": "050-7513-5209", 
                "homepage": "http://www.ricot.com", 
                "houseco": "", 
                "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/13/d4dd7c4a-8c96-4169-8209-db2c628b8918.jpg", 
                "message": "住宅の設計は、施主が望む生活のありかたと敷地がもつポテンシャル、この2つを自然に関係づけることのできるかたちを探す作業だと思います。施主も私たちもぴたりとくる、そんなかたちを探すため、力を尽くします。", 
                "mobile_email": "test@docomo.ne.jp", 
                "mobile_phone": "000-0000-0000", 
                "organization": "", 
                "post_to_facebook": false, 
                "post_to_twitter": false, 
                "pref": 14, 
                "pro_id": 1, 
                "pro_license": null, 
                "qualification_image": "", 
                "representative_name": "代表者名", 
                "representative_name_h": "だいひょうしゃめい", 
                "sex": "1", 
                "show_address": "神奈川県川崎市高津区下作延", 
                "show_address_short": "神奈川県川崎市高津区", 
                "show_appreciation_like_count": 1, 
                "show_birth_date": "2014年05月15日", 
                "show_establishment_date": null, 
                "show_pref": "神奈川県", 
                "show_representative_name": null, 
                "show_sex": "女性", 
                "staff_name": "スタッフ名", 
                "staff_name_h": "すたっふめい", 
                "tel": "044-272-6932", 
                "twitter": "", 
                "updated_at": "2014-05-15 16:50:06", 
                "updated_date": "2014年 5月15日", 
                "updated_timastamp": 1400140206, 
                "zip1": "213", 
                "zip2": "0033"
            }, 
            "proposal_chats": [
                {
                    "chattable_type": "Pro", 
                    "created_at": "2014-05-19 15:32:09", 
                    "created_date": "2014年 5月19日", 
                    "created_timestamp": 1400481129, 
                    "deleted": null, 
                    "id": 2, 
                    "message": "テスト専門家メッセージ", 
                    "proposal_id": 1, 
                    "updated_at": "2014-05-19 15:32:12", 
                    "updated_date": "2014年 5月19日", 
                    "updated_timastamp": 1400481132
                }, 
                {
                    "chattable_type": "User", 
                    "created_at": "2014-05-19 15:17:09", 
                    "created_date": "2014年 5月19日", 
                    "created_timestamp": 1400480229, 
                    "deleted": null, 
                    "id": 1, 
                    "message": "テストユーザメッセージ", 
                    "proposal_id": 1, 
                    "updated_at": "2014-05-19 15:17:19", 
                    "updated_date": "2014年 5月19日", 
                    "updated_timastamp": 1400480239
                }
            ], 
            "show_days_estimate": "1〜3日", 
            "show_end_date": "2014年 4月21日", 
            "show_start_date": "2014年 4月21日", 
            "start_date": "2014-04-21", 
            "status": 1, 
            "status_pro_description": "保留中", 
            "status_user_description": "保留中", 
            "title": "応募ダミータイトル1 □□□□●□□□□■", 
            "updated_at": "2014-05-15 16:55:01", 
            "updated_date": "2014年 5月15日", 
            "updated_timastamp": 1400140501
        }
    }
}
```

#クレカ 支払い
  URL | /proposals/:id/payments/credit_card  
  メソッド | POST  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
id | integer | 応募ID | | |
payment[card_number] | integer | カード番号 | | |
payment[card_expire]| integer | カード期限 | | |
payment[security_code] | integer | セキュリティーコード | | |
payment[payment_option] | integer | 支払い方法 | | "1"=>"一括払い", "3"=>"3回払い", "5"=>"5回払い", "6"=>"6回払い", "10"=>"10回払い", "12"=>"12回払い", "15"=>"15回払い", "18"=>"18回払い", "20"=>"20回払い", "24"=>"24回払い", "revolving"=>"リボ払い" |

##レスポンス

#銀行振込情報入力

  URL | /proposals/:id/payments/credit_card  
  メソッド | POST  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | ○ | |
id | integer | 応募ID | ○ | |
payment[card_number] | integer | カード番号 | ○ | |
payment[card_expire]| integer | カード期限 | ○ | |
payment[security_code] | integer | セキュリティーコード | ○ | |

##レスポンス


#完工報告（小工事）
  URL | /projects/:id/report_completion_furniture  
  メソッド | PUT  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | ○ | |
id | integer |プロジェクトID | ○ | |

##レスポンス
```
{
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {}
}
```

＃プロジェクト依頼(小工事)
  URL | /request_furnituree  
  メソッド | POST  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
job[title] | string | ジョブタイトル | ○ | |
job[message] | string | ジョブメッセージ | ○ | |
job[plan_id] | integer | ジョブID | ○ | |
pro_id | integer | 専門家ID | ○ | |

##レスポンス
成功時 
  ```
  {
      "meta": {
          "code": 0, 
          "message": null
      }, 
      "response": {}
  }
  ```
失敗時 
  ```
  {
      "meta": {
          "code": 100, 
          "message": "パラメータが不正です"
      }, 
      "response": {
          "errors": [
              "〜を入力してください"
          ]
      }
  }
  ```

異常時 
  ```
  {
      "meta": {
          "code": 2, 
          "message": "Failed to save"
      }, 
      "response": {
          "errors": null
      }
  }
  ```

#発注
  URL | proposals/:proposal_id/nominate  
  メソッド | PUT  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
proposal_id | integer | ジョブタイトル | | |
determinate_message | integer | 発注メッセージ | | |
##レスポンス


#要望選択項目取得
  URL | proposals//plans/:scale_code/maps  
  メソッド | GET  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | ○ | |
scale_code | integer | 要望 | | |
plan | integer | 要望 | | |

##レスポンス
大
```
{
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {
        "plan_map": {
            "budget_code": {
                "0": "1000万円未満", 
                "1": "1000万円以上〜1500万円未満", 
                "10": "3500万円以上〜4000万円未満", 
                "2": "1500万円以上〜2000万円未満", 
                "3": "2000万円以上〜2500万円未満", 
                "4": "2500万円以上〜3000万円未満", 
                "5": "3000万円以上〜3500万円未満", 
                "6": "4000万円以上〜4500万円未満", 
                "7": "4500万円以上〜5000万円未満", 
                "8": "5000万円以上", 
                "9": "未検討"
            }, 
            "budget_for_site_code_for_build": {
                "0": "1000万円未満", 
                "1": "1000万円以上〜1500万円未満", 
                "10": "3500万円以上〜4000万円未満", 
                "2": "1500万円以上〜2000万円未満", 
                "3": "2000万円以上〜2500万円未満", 
                "4": "2500万円以上〜3000万円未満", 
                "5": "3000万円以上〜3500万円未満", 
                "6": "4000万円以上〜4500万円未満", 
                "7": "4500万円以上〜5000万円未満", 
                "8": "5000万円以上", 
                "9": "未検討"
            }, 
            "floor_area_code_for_build": {
                "0": "50㎡未満", 
                "1": "50㎡以上〜100㎡未満", 
                "2": "100㎡以上〜150㎡未満", 
                "3": "150㎡以上〜200㎡未満", 
                "4": "200㎡以上〜300㎡未満", 
                "5": "300㎡以上", 
                "6": "未検討"
            }, 
            "intend_to_buy_site_for_build": {
                "false": "なし", 
                "true": "あり"
            }, 
            "process": {
                "image_photos": "イメージ写真", 
                "what": "なにを？", 
                "with_whom": "だれと？"
            }, 
            "scale_code": {
                "1": "build", 
                "2": "remodel", 
                "3": "furniture"
            }, 
            "scale_description": "大工事（新築・リノベーション）", 
            "site_area_code_for_build": {
                "0": "50㎡未満", 
                "1": "50㎡以上〜100㎡未満", 
                "2": "100㎡以上〜150㎡未満", 
                "3": "150㎡以上〜200㎡未満", 
                "4": "200㎡以上〜300㎡未満", 
                "5": "300㎡以上", 
                "6": "未検討"
            }, 
            "site_pref": {
                "1": "北海道", 
                "10": "群馬県", 
                "11": "埼玉県", 
                "12": "千葉県", 
                "13": "東京都", 
                "14": "神奈川県", 
                "15": "新潟県", 
                "16": "富山県", 
                "17": "石川県", 
                "18": "福井県", 
                "19": "山梨県", 
                "2": "青森県", 
                "20": "長野県", 
                "21": "岐阜県", 
                "22": "静岡県", 
                "23": "愛知県", 
                "24": "三重県", 
                "25": "滋賀県", 
                "26": "京都府", 
                "27": "大阪府", 
                "28": "兵庫県", 
                "29": "奈良県", 
                "3": "岩手県", 
                "30": "和歌山県", 
                "31": "鳥取県", 
                "32": "島根県", 
                "33": "岡山県", 
                "34": "広島県", 
                "35": "山口県", 
                "36": "徳島県", 
                "37": "香川県", 
                "38": "愛媛県", 
                "39": "高知県", 
                "4": "宮城県", 
                "40": "福岡県", 
                "41": "佐賀県", 
                "42": "長崎県", 
                "43": "熊本県", 
                "44": "大分県", 
                "45": "宮崎県", 
                "46": "鹿児島県", 
                "47": "沖縄県", 
                "48": "海外", 
                "5": "秋田県", 
                "6": "山形県", 
                "7": "福島県", 
                "8": "茨城県", 
                "9": "栃木県"
            }, 
            "type_code": {
                "0": "新築注文住宅", 
                "1": "リノベーション（マンション）", 
                "2": "リノベーション（戸建て）"
            }
        }
    }
}
```
中
```
{
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {
        "plan_map": {
            "budget_code": {
                "200": "100万円未満", 
                "201": "100万円以上〜150万円未満", 
                "202": "150万円以上〜200万円未満", 
                "203": "200万円以上〜250万円未満", 
                "204": "250万円以上〜300万円未満", 
                "205": "300万円以上〜350万円未満", 
                "206": "350万円以上〜400万円未満", 
                "207": "400万円以上〜450万円未満", 
                "208": "450万円以上〜500万円未満", 
                "209": "500万円以上", 
                "299": "未検討"
            }, 
            "process": {
                "image_photos": "イメージ写真", 
                "what": "なにを？", 
                "with_whom": "だれと？"
            }, 
            "scale_code": {
                "1": "build", 
                "2": "remodel", 
                "3": "furniture"
            }, 
            "scale_description": "中工事（リフォーム）", 
            "site_pref": {
                "1": "北海道", 
                "10": "群馬県", 
                "11": "埼玉県", 
                "12": "千葉県", 
                "13": "東京都", 
                "14": "神奈川県", 
                "15": "新潟県", 
                "16": "富山県", 
                "17": "石川県", 
                "18": "福井県", 
                "19": "山梨県", 
                "2": "青森県", 
                "20": "長野県", 
                "21": "岐阜県", 
                "22": "静岡県", 
                "23": "愛知県", 
                "24": "三重県", 
                "25": "滋賀県", 
                "26": "京都府", 
                "27": "大阪府", 
                "28": "兵庫県", 
                "29": "奈良県", 
                "3": "岩手県", 
                "30": "和歌山県", 
                "31": "鳥取県", 
                "32": "島根県", 
                "33": "岡山県", 
                "34": "広島県", 
                "35": "山口県", 
                "36": "徳島県", 
                "37": "香川県", 
                "38": "愛媛県", 
                "39": "高知県", 
                "4": "宮城県", 
                "40": "福岡県", 
                "41": "佐賀県", 
                "42": "長崎県", 
                "43": "熊本県", 
                "44": "大分県", 
                "45": "宮崎県", 
                "46": "鹿児島県", 
                "47": "沖縄県", 
                "48": "海外", 
                "5": "秋田県", 
                "6": "山形県", 
                "7": "福島県", 
                "8": "茨城県", 
                "9": "栃木県"
            }, 
            "type_code": {
                "200": "内装のリフォーム", 
                "201": "建具のリフォーム", 
                "202": "外装のリフォーム", 
                "203": "水廻りのリフォーム", 
                "204": "増築・改築", 
                "299": "その他"
            }
        }
    }
}
```
小
```
{
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {
        "plan_map": {
            "budget_code": {
                "100": "10万円未満", 
                "101": "10万円以上〜15万円未満", 
                "102": "15万円以上〜20万円未満", 
                "103": "20万円以上〜25万円未満", 
                "104": "25万円以上〜30万円未満", 
                "105": "30万円以上〜35万円未満", 
                "106": "35万円以上〜40万円未満", 
                "107": "40万円以上〜45万円未満", 
                "108": "45万円以上〜50万円未満", 
                "199": "未検討"
            }, 
            "process": {
                "image_photos": "イメージ写真", 
                "what": "なにを？", 
                "with_whom": "だれと？"
            }, 
            "scale_code": {
                "1": "build", 
                "2": "remodel", 
                "3": "furniture"
            }, 
            "scale_description": "小工事（家具）", 
            "site_pref": {
                "1": "北海道", 
                "10": "群馬県", 
                "11": "埼玉県", 
                "12": "千葉県", 
                "13": "東京都", 
                "14": "神奈川県", 
                "15": "新潟県", 
                "16": "富山県", 
                "17": "石川県", 
                "18": "福井県", 
                "19": "山梨県", 
                "2": "青森県", 
                "20": "長野県", 
                "21": "岐阜県", 
                "22": "静岡県", 
                "23": "愛知県", 
                "24": "三重県", 
                "25": "滋賀県", 
                "26": "京都府", 
                "27": "大阪府", 
                "28": "兵庫県", 
                "29": "奈良県", 
                "3": "岩手県", 
                "30": "和歌山県", 
                "31": "鳥取県", 
                "32": "島根県", 
                "33": "岡山県", 
                "34": "広島県", 
                "35": "山口県", 
                "36": "徳島県", 
                "37": "香川県", 
                "38": "愛媛県", 
                "39": "高知県", 
                "4": "宮城県", 
                "40": "福岡県", 
                "41": "佐賀県", 
                "42": "長崎県", 
                "43": "熊本県", 
                "44": "大分県", 
                "45": "宮崎県", 
                "46": "鹿児島県", 
                "47": "沖縄県", 
                "48": "海外", 
                "5": "秋田県", 
                "6": "山形県", 
                "7": "福島県", 
                "8": "茨城県", 
                "9": "栃木県"
            }, 
            "type_code": null
        }
    }
}
```

#利用規約同意
  URL | /agree_to_terms  
  メソッド | PUT  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | ○ | |
##レスポンス
```
{
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {
        "user_data": {
            "agree_to_terms": {
                "agree_to_terms": true
            }, 
            "authentication": {
                "post_to_facebook": true, 
                "post_to_twitter": false
            }, 
            "introductions": [
                {
                    "created_at": "2014-05-15 15:22:22", 
                    "created_date": "2014年 5月15日", 
                    "created_timestamp": 1400134942, 
                    "human_status_name": "新規", 
                    "id": 1, 
                    "member_id": 1, 
                    "member_type": "User", 
                    "status_name": "new", 
                    "type": "IntroductionUserClip", 
                    "updated_at": "2014-05-15 15:22:22", 
                    "updated_date": "2014年 5月15日", 
                    "updated_timastamp": 1400134942
                }
            ], 
            "onboarding_tour": {
                "created_at": "2014-05-15 15:22:22", 
                "created_date": "2014年 5月15日", 
                "created_timestamp": 1400134942, 
                "human_status_name": "新規", 
                "id": 1, 
                "status_name": "new", 
                "updated_at": "2014-05-15 15:22:22", 
                "updated_date": "2014年 5月15日", 
                "updated_timastamp": 1400134942, 
                "user_id": 1
            }
        }
    }
}
```
#sns投稿
  URL | /post_to_sns  
  メソッド | POST  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | ○ | |
id | integer | 認証トークン | ○ | |
type | string | タイプ（どの画面をシェアするか） | ○ | マガジン詳細: content, 実績詳細: work, キャンバス: clip, 専門家プロフィール: pro_profile|
target | string | ターゲット | ○ | 投稿先SNS（"twitter", "facebook" のどちらか、または両方） |

##レスポンス

#プロジェクト依頼(小・中・大工事)
  URL /project_request  
  METHOD POST  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
scale_code | integer | 工事規模 | ○ | |
pro_id | integer | 専門家ID | ○ | |
request_message | string | 依頼メッセージ | ○ | |
plan_id | integer | 要望ID | ○ | |

##レスポンス
成功時 :
  ```
  {
      "meta": {
          "code": 0, 
          "message": null
      }, 
      "response": {}
  }
  ```
失敗時 :
  ```
  {
      "meta": {
          "code": 100, 
          "message": "パラメータが不正です"
      }, 
      "response": {
          "errors": [
              "依頼メッセージを入力してください"
          ]
      }
  }
  ```

#応募チャットメッセージ送信
  URL | /proposals/:proposal_id/proposal_chats  
  メソッド | POST  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | ○ | |
proposal_id | integer | 応募ID | ○ | |
proposal_chat[message] | string | メッセージ | ○ | |

##レスポンス
成功時 
  ```
  {
      "meta": {
          "code": 0, 
          "message": null
      }, 
      "response": {}
  }
  ```
  
失敗時 
  ```
  {
      "meta": {
          "code": 100, 
          "message": "パラメータが不正です"
      }, 
      "response": {
          "errors": [
              "メッセージを入力してください"
          ]
      }
  }
  ```
  
異常時 
  ```
  {
      "meta": {
          "code": 2, 
          "message": "Failed to save"
      }, 
      "response": {
          "errors": null
      }
  }
  ```


#応募チャットメッセージ削除
  URL | /proposal_chats/:id  
  メソッド | POST  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | ○ | |
auth_token | string | 認証トークン | ○ | |
id | integer | 応募メッセージID | ○ | |

##レスポンス
成功時 
  ```
  {
      "meta": {
          "code": 0, 
          "message": null
      }, 
      "response": {}
  }
  ```
異常時 
```
  {
    "meta": {
        "code": 2, 
        "message": "Failed to save"
    }, 
    "response": {
        "errors": null
    }
  }
```

#専門家情報取得
  URL | /plan_pros  
  メソッド | GET  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
plan_id | integer | プランID | | |
favorite_pros | integer | お気に入り専門家 | | 基本情報のみ |
nominated_pros | string | 過去に発注した専門家 | | 基本情報のみ |
recommend_pros | string | おすすめ専門家 | | 基本情報のみ |
pros_count_all | string | 専門家総数 | | 基本情報のみ |

##レスポンス
```
{
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {
        "favorite_pros": [
            {
                "access_token": "27a064932d33d96c0b54bdf7442d93493fb64942", 
                "email": "test_pro1@example.com", 
                "id": 1, 
                "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/13/63e5504f-6a40-483b-b96c-985287627da7.jpg", 
                "name": "都留理子建築設計スタジオ"
            }],
        "nominated_pros": [
            {
                "access_token": "27a064932d33d96c0b54bdf7442d93493fb64942", 
                "email": "test_pro1@example.com", 
                "id": 1, 
                "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/13/63e5504f-6a40-483b-b96c-985287627da7.jpg", 
                "name": "都留理子建築設計スタジオ"
            }],
        "pros_count_all": 10, 
        "recommend_pros": [
            {
                "access_token": "27a064932d33d96c0b54bdf7442d93493fb64942", 
                "email": "test_pro1@example.com", 
                "id": 1, 
                "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/13/63e5504f-6a40-483b-b96c-985287627da7.jpg", 
                "name": "都留理子建築設計スタジオ"
            }] 
}
```
#ジョブキャンセル
  URL | /jobs/:id/cancel  
  メソッド | PUT  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | ○ | |
id | integer | ジョブID | ○ | |
##レスポンス

#設定
  URL | /setup  
  メソッド | GET  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
##レスポンス
```
{
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {
        "setup": {
            "base_uri": "http://sumikalemon.monstar.mydns.jp"
        }
    }
}
```

#こんなものをつくる
  URL | /works/:access_token/plan_to_makelikethis  
  メソッド | GET  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
access_token | string | 実績アクセストークン | | |
##レスポンス
```
{
    "meta": {
        "code": 0, 
        "message": null
    }, 
    "response": {
        "images": [
            {
                "work_photo": {
                    "attachable_id": 24, 
                    "attachable_type": "Work", 
                    "comment": null, 
                    "created_at": "2014-06-17 17:27:17", 
                    "deleted_at": null, 
                    "display_order": 0, 
                    "height": 493, 
                    "id": 129, 
                    "resource": {
                        "resource": {
                            "large": {
                                "url": "/uploads/work_photo/resource/129/large_a0f65b8b-e81d-441d-adda-fd041ac0696d.png"
                            }, 
                            "square": {
                                "url": "/uploads/work_photo/resource/129/square_a0f65b8b-e81d-441d-adda-fd041ac0696d.png"
                            }, 
                            "thumb": {
                                "url": "/uploads/work_photo/resource/129/thumb_a0f65b8b-e81d-441d-adda-fd041ac0696d.png"
                            }, 
                            "url": "/uploads/work_photo/resource/129/a0f65b8b-e81d-441d-adda-fd041ac0696d.png", 
                            "w120xh120": {
                                "url": "/uploads/work_photo/resource/129/w120xh120_a0f65b8b-e81d-441d-adda-fd041ac0696d.png"
                            }, 
                            "w140xh140": {
                                "url": "/uploads/work_photo/resource/129/w140xh140_a0f65b8b-e81d-441d-adda-fd041ac0696d.png"
                            }, 
                            "w220xh220": {
                                "url": "/uploads/work_photo/resource/129/w220xh220_a0f65b8b-e81d-441d-adda-fd041ac0696d.png"
                            }, 
                            "w230xh200": {
                                "url": "/uploads/work_photo/resource/129/w230xh200_a0f65b8b-e81d-441d-adda-fd041ac0696d.png"
                            }, 
                            "w300x": {
                                "url": "/uploads/work_photo/resource/129/w300x_a0f65b8b-e81d-441d-adda-fd041ac0696d.png"
                            }, 
                            "w300xh180": {
                                "url": "/uploads/work_photo/resource/129/w300xh180_a0f65b8b-e81d-441d-adda-fd041ac0696d.png"
                            }, 
                            "w300xh200": {
                                "url": "/uploads/work_photo/resource/129/w300xh200_a0f65b8b-e81d-441d-adda-fd041ac0696d.png"
                            }, 
                            "w360xh240": {
                                "url": "/uploads/work_photo/resource/129/w360xh240_a0f65b8b-e81d-441d-adda-fd041ac0696d.png"
                            }, 
                            "w40xh40": {
                                "url": "/uploads/work_photo/resource/129/w40xh40_a0f65b8b-e81d-441d-adda-fd041ac0696d.png"
                            }, 
                            "w48xh48": {
                                "url": "/uploads/work_photo/resource/129/w48xh48_a0f65b8b-e81d-441d-adda-fd041ac0696d.png"
                            }, 
                            "w80xh80": {
                                "url": "/uploads/work_photo/resource/129/w80xh80_a0f65b8b-e81d-441d-adda-fd041ac0696d.png"
                            }
                        }
                    }, 
                    "type": "WorkPhoto", 
                    "updated_at": "2014-06-17 17:27:17", 
                    "width": 1000
                }
            }],
        "keyword_list": "机 椅子", 
        "process": "what", 
        "scale_code": 3
      }
}
```

#ジョブ検索
  URL | /api/v1/jobs_search  
  メソッド | GET  
##パラメータ
パラメータ名  | 型 | 内容 | 必須 | 備考
|:--:|:--:|:--:|:--:|:--:|:--:|
auth_token | string | 認証トークン | | |
q[status_eq]| integer | 現在募集中か否か | | 0 or 1 |
q[plan_budget_gteq]| integer | 予算いくらから | | 数値 |
q[plan_budget_lteq]| integer | 予算いくらまで | | 数値 |
q[plan_site_pref_eq]| integer | 地域 | | 県コード |
q[search_text_cont]| string | キーワード | | テキスト |
q[s]| string | ソート方法 | | '登録順　期限が短い順
'created_at desc' or 'expired_a +asc' |
page| string | ページ | | 数値 |

##レスポンス
```
        "jobs": [
            {
                "created_at": "2014-06-16 20:30:45", 
                "created_date": "2014年 6月16日", 
                "created_timestamp": 1402918245, 
                "expired_at": "2014-06-23T16:30:45+09:00", 
                "expired_timestamp": 1403508645, 
                "id": 6, 
                "message": "ジョブメッセージダミー6 plan:6 ¥n□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■", 
                "plan": {
                    "budget": 100000, 
                    "budget_for_site": 10000000, 
                    "created_at": "2014-06-16 20:30:44", 
                    "created_date": "2014年 6月16日", 
                    "created_timestamp": 1402918244, 
                    "date_for_completion": "2014-12-01", 
                    "details": "希望工事内容詳細ダミー6 user:2 scale:3 ¥n□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■", 
                    "first_process": "what", 
                    "floor_area_code": null, 
                    "id": 6, 
                    "intend_to_buy_site": false, 
                    "plan_map": {
                        "floor_area_code_for_build": {
                            "0": "50㎡未満", 
                            "1": "50㎡以上〜100㎡未満", 
                            "2": "100㎡以上〜150㎡未満", 
                            "3": "150㎡以上〜200㎡未満", 
                            "4": "200㎡以上〜300㎡未満", 
                            "5": "300㎡以上", 
                            "6": "未検討"
                        }, 
                        "intend_to_buy_site_for_build": {
                            "false": "なし", 
                            "true": "あり"
                        }, 
                        "process": {
                            "build": {
                                "details": "詳細を入力してください", 
                                "what": "何をつくりますか？", 
                                "with_whom": "どの専門家とつくりますか？"
                            }, 
                            "furniture": {
                                "details": "詳細を入力してください", 
                                "what": "何をつくりますか？", 
                                "with_whom": "どの専門家とつくりますか？"
                            }, 
                            "remodel": {
                                "details": "詳細を入力してください", 
                                "what": "何をつくりますか？", 
                                "with_whom": "どの専門家とつくりますか？"
                            }
                        }, 
                        "scale_code": {
                            "1": "build", 
                            "2": "remodel", 
                            "3": "furniture"
                        }, 
                        "scale_description": {
                            "build": "新築・リノベーション", 
                            "furniture": "暮らしのカスタマイズ", 
                            "remodel": "リフォーム"
                        }, 
                        "site_area_code_for_build": {
                            "0": "50㎡未満", 
                            "1": "50㎡以上〜100㎡未満", 
                            "2": "100㎡以上〜150㎡未満", 
                            "3": "150㎡以上〜200㎡未満", 
                            "4": "200㎡以上〜300㎡未満", 
                            "5": "300㎡以上", 
                            "6": "未検討"
                        }, 
                        "site_pref": {
                            "1": "北海道", 
                            "10": "群馬県", 
                            "11": "埼玉県", 
                            "12": "千葉県", 
                            "13": "東京都", 
                            "14": "神奈川県", 
                            "15": "新潟県", 
                            "16": "富山県", 
                            "17": "石川県", 
                            "18": "福井県", 
                            "19": "山梨県", 
                            "2": "青森県", 
                            "20": "長野県", 
                            "21": "岐阜県", 
                            "22": "静岡県", 
                            "23": "愛知県", 
                            "24": "三重県", 
                            "25": "滋賀県", 
                            "26": "京都府", 
                            "27": "大阪府", 
                            "28": "兵庫県", 
                            "29": "奈良県", 
                            "3": "岩手県", 
                            "30": "和歌山県", 
                            "31": "鳥取県", 
                            "32": "島根県", 
                            "33": "岡山県", 
                            "34": "広島県", 
                            "35": "山口県", 
                            "36": "徳島県", 
                            "37": "香川県", 
                            "38": "愛媛県", 
                            "39": "高知県", 
                            "4": "宮城県", 
                            "40": "福岡県", 
                            "41": "佐賀県", 
                            "42": "長崎県", 
                            "43": "熊本県", 
                            "44": "大分県", 
                            "45": "宮崎県", 
                            "46": "鹿児島県", 
                            "47": "沖縄県", 
                            "48": "海外", 
                            "5": "秋田県", 
                            "6": "山形県", 
                            "7": "福島県", 
                            "8": "茨城県", 
                            "9": "栃木県"
                        }, 
                        "type_code": {
                            "build": {
                                "0": "新築注文住宅", 
                                "1": "リノベーション（マンション）", 
                                "2": "リノベーション（戸建て）", 
                                "3": "集合住宅", 
                                "4": "オフィス", 
                                "5": "店舗", 
                                "6": "診療所", 
                                "7": "ビル", 
                                "8": "その他"
                            }, 
                            "furniture": {
                                "": "暮らしのカスタマイズ"
                            }, 
                            "remodel": {
                                "201": "水廻りのリフォーム", 
                                "202": "内装のリフォーム", 
                                "203": "建具のリフォーム", 
                                "204": "外装のリフォーム", 
                                "205": "増築・改築", 
                                "299": "その他"
                            }
                        }
                    }, 
                    "pro_id": null, 
                    "scale_code": 3, 
                    "show_budget": "1,000,000,000円", 
                    "show_budget_for_site": "100,000,000,000円", 
                    "show_date_for_completion": "2014年12月 1日", 
                    "show_floor_area": null, 
                    "show_intend_to_buy_site": null, 
                    "show_scale": "暮らしのカスタマイズ", 
                    "show_site_area": null, 
                    "show_site_pref": "山形県", 
                    "show_type": "暮らしのカスタマイズ", 
                    "site_addr1": "敷地の市区町村", 
                    "site_addr2": "敷地の町名", 
                    "site_addr3": "敷地の番地", 
                    "site_addr4": "敷地の建物名", 
                    "site_area_code": null, 
                    "site_pref": 6, 
                    "site_zip1": "000", 
                    "site_zip2": "0000", 
                    "status": 0, 
                    "tab_validations": {
                        "details": true, 
                        "what": false, 
                        "with_whom": false
                    }, 
                    "tags": "タイトル", 
                    "type_code": null, 
                    "updated_at": "2014-06-16 20:30:45", 
                    "updated_date": "2014年 6月16日", 
                    "updated_timestamp": 1402918245, 
                    "user_id": 2
                }, 
                "plan_updated_at": "2014-06-16T20:25:32+09:00", 
                "plan_updated_timestamp": 1402917932, 
                "proposals": [
                    {
                        "cancel_message": "辞退メッセージ", 
                        "cancel_title": "辞退タイトル", 
                        "contract_type_option": {
                            "その他の契約": 3, 
                            "工事請負契約": 1, 
                            "設計監理委託契約": 2
                        }, 
                        "created_at": "2014-06-16 20:30:46", 
                        "created_date": "2014年 6月16日", 
                        "created_timestamp": 1402918246, 
                        "days_estimate_code": 1, 
                        "determinate_message": "本依頼されたときのユーザーからのメッセージ", 
                        "determinated_at": "2014-06-16T20:25:32+09:00", 
                        "determinated_timestamp": 1402917932, 
                        "end_date": "2014-04-21", 
                        "id": 18, 
                        "message": "応募ダミーメッセージ18 job:6 pro:3 ¥n□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■", 
                        "nominate_message": "仮発注されたときのユーザーからのメッセージ", 
                        "nominated_at": "2014-06-16T20:25:32+09:00", 
                        "nominated_timestamp": 1402917932, 
                        "offer_price": 100000, 
                        "pre_offer_price": 100000, 
                        "pro": {
                            "access_token": "021c44129b869e539655b49dec73b8063423550d", 
                            "email": "test_pro3@example.com", 
                            "id": 3, 
                            "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/43/7f237e6e-b99f-42df-8e03-8b137e31dde6.jpg", 
                            "name": "東島 鋭建築設計工房"
                        }, 
                        "response_message": null, 
                        "responsed_at": null, 
                        "responsed_date": null, 
                        "responsed_timestamp": null, 
                        "show_contract_type": null, 
                        "show_days_estimate": "1日以内", 
                        "show_end_date": "2014年 4月21日 (月)", 
                        "show_offer_price": "100,000円", 
                        "show_pre_offer_price": "1,000,000,000円", 
                        "show_start_date": "2014年 4月21日 (月)", 
                        "start_date": "2014-04-21", 
                        "status": -1, 
                        "status_pro_description": null, 
                        "status_user_description": null, 
                        "title": "応募ダミータイトル18 □□□□●□□□□■", 
                        "updated_at": "2014-06-16 20:30:46", 
                        "updated_date": "2014年 6月16日", 
                        "updated_timestamp": 1402918246
                    }, 
                    {
                        "cancel_message": "辞退メッセージ", 
                        "cancel_title": "辞退タイトル", 
                        "contract_type_option": {
                            "その他の契約": 3, 
                            "工事請負契約": 1, 
                            "設計監理委託契約": 2
                        }, 
                        "created_at": "2014-06-16 20:30:46", 
                        "created_date": "2014年 6月16日", 
                        "created_timestamp": 1402918246, 
                        "days_estimate_code": 1, 
                        "determinate_message": "本依頼されたときのユーザーからのメッセージ", 
                        "determinated_at": "2014-06-16T20:25:32+09:00", 
                        "determinated_timestamp": 1402917932, 
                        "end_date": "2014-04-21", 
                        "id": 17, 
                        "message": "応募ダミーメッセージ17 job:6 pro:2 ¥n□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■", 
                        "nominate_message": "仮発注されたときのユーザーからのメッセージ", 
                        "nominated_at": "2014-06-16T20:25:32+09:00", 
                        "nominated_timestamp": 1402917932, 
                        "offer_price": 100000, 
                        "pre_offer_price": 100000, 
                        "pro": {
                            "access_token": "338c3a850917f3a7abacf31b0c3b090b8c62df90", 
                            "email": "test_pro2@example.com", 
                            "id": 2, 
                            "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/38/0bc53226-6e8b-4b1b-8e0c-4ae1857da1ef.jpg", 
                            "name": "荒谷省午建築研究所"
                        }, 
                        "response_message": null, 
                        "responsed_at": null, 
                        "responsed_date": null, 
                        "responsed_timestamp": null, 
                        "show_contract_type": null, 
                        "show_days_estimate": "1日以内", 
                        "show_end_date": "2014年 4月21日 (月)", 
                        "show_offer_price": "100,000円", 
                        "show_pre_offer_price": "1,000,000,000円", 
                        "show_start_date": "2014年 4月21日 (月)", 
                        "start_date": "2014-04-21", 
                        "status": -1, 
                        "status_pro_description": null, 
                        "status_user_description": null, 
                        "title": "応募ダミータイトル17 □□□□●□□□□■", 
                        "updated_at": "2014-06-16 20:30:46", 
                        "updated_date": "2014年 6月16日", 
                        "updated_timestamp": 1402918246
                    }, 
                    {
                        "cancel_message": "辞退メッセージ", 
                        "cancel_title": "辞退タイトル", 
                        "contract_type_option": {
                            "その他の契約": 3, 
                            "工事請負契約": 1, 
                            "設計監理委託契約": 2
                        }, 
                        "created_at": "2014-06-16 20:30:46", 
                        "created_date": "2014年 6月16日", 
                        "created_timestamp": 1402918246, 
                        "days_estimate_code": 1, 
                        "determinate_message": "本依頼されたときのユーザーからのメッセージ", 
                        "determinated_at": "2014-06-16T20:25:32+09:00", 
                        "determinated_timestamp": 1402917932, 
                        "end_date": "2014-04-21", 
                        "id": 16, 
                        "message": "応募ダミーメッセージ16 job:6 pro:1 ¥n□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■□□□□●□□□□■", 
                        "nominate_message": "仮発注されたときのユーザーからのメッセージ", 
                        "nominated_at": "2014-06-16T20:25:32+09:00", 
                        "nominated_timestamp": 1402917932, 
                        "offer_price": 100000, 
                        "pre_offer_price": 100000, 
                        "pro": {
                            "access_token": "9d4b357ee4c4c89e98b383c845cec91fc177400b", 
                            "email": "test_pro1@example.com", 
                            "id": 1, 
                            "image_url": "http://localhost:3000/uploads/photo_of_pro_profile/resource/13/f39126fa-4ede-450b-b67e-39c056c42b41.jpg", 
                            "name": "都留理子建築設計スタジオ"
                        }, 
                        "response_message": null, 
                        "responsed_at": null, 
                        "responsed_date": null, 
                        "responsed_timestamp": null, 
                        "show_contract_type": null, 
                        "show_days_estimate": "1日以内", 
                        "show_end_date": "2014年 4月21日 (月)", 
                        "show_offer_price": "100,000円", 
                        "show_pre_offer_price": "1,000,000,000円", 
                        "show_start_date": "2014年 4月21日 (月)", 
                        "start_date": "2014-04-21", 
                        "status": -1, 
                        "status_pro_description": null, 
                        "status_user_description": null, 
                        "title": "応募ダミータイトル16 □□□□●□□□□■", 
                        "updated_at": "2014-06-16 20:30:46", 
                        "updated_date": "2014年 6月16日", 
                        "updated_timestamp": 1402918246
                    }
                ], 
                "public": true, 
                "reason_why_nobody_chosen_code": null, 
                "show_reason_why_nobody_chosen": null, 
                "status": 1, 
                "title": "ジョブタイトルダミー6 □□□□●□□□□■", 
                "updated_at": "2014-06-16 20:30:45", 
                "updated_date": "2014年 6月16日", 
                "updated_timestamp": 1402918245
            }]
```