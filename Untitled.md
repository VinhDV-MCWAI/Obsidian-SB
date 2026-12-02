**

- tìm hiểu vấn đề shipper gọi nhận hàng
    
- Ở các công nghệ thường có sẵn các package, library,... cho các chức năng: auth, aws s3, mail... nếu có chức năng nào đó thử tìm hiểu và thông báo có cho phép sử dụng thì dùng lại ko cần làm thủ công
    
- Có package, thư viện, tool, handle lưu trữ lịch sử thao tác, có thể rollback.
    
- Check transaction commit rollback data trong luồng xử lý và thông báo log cần thiết
    
- Update file thủ công cần validate thủ công: format, tên, loại, kích thước, metadata
    
- Xử lý cần thanh tiến trình or onload, để tránh user thực hiện việc khác: reload browser, close tab + page
    
- Disable button click nhiều lần
    
- cors + csrf form submit
    
- Có thông báo xác nhận thay đổi trước khi thay đổi
    
- Tìm hiểu các case xử lý dọn dẹp dữ liệu DB, mail, file. Khi mất mạng, close tab, page, browser, tắt máy,.. Case mail tìm hiểu riêng. Case file và data có thể set status và có job định kỳ verify để retry or rollback data và clear data
    
- Case upload file cần đặt status và có service or cloud or image quét: virus xong thì mới update status để sử dụng, ko thì disable
    
- Chữ quá dài, css để ẩn or hiển thị xuống dòng
    
- Responsive cho từng loại kích thước màn hình, các element đó hiển thị, kích thước, sử dụng ra sao.
    
- Chức năng search: phân chia độ ưu tiên. Search theo keyword trước, đồng thời quản lý thêm từ đồng nghĩa keyword để lấy keyword đó ra search. Search theo nội dung ưu tiên như: title, short desc, desc, content,... sau đó sắp xếp, lọc lựa chọn giới hạn, pagination nếu cần
    
- CPS website
    
- FE và BE cùng công nghệ: quy ước setting, validate, message, const, enum, lang... dùng đồng bộ cho tối ưu
    
- Dialog dùng chung: header thay đổi title từng chức năng, có button x để close, hiển thị cố định. Body có thay đổi theo từng chức năng, có thể scroll nếu quá dài. Footer hiển thị cố định, có list button thay đổi theo từng chức năng. Click ra ngoài close dialog, có notification confirm thay đổi khi submit or loại bỏ thay đổi để close dialog
    
- Dùng lighthouse google dev tool để check SEO
    
- Nếu có tính năng gửi mail cần kiểm tra: mail đúng định dạng không, còn sống không, có tồn tại không, mail gửi và cả mail nhận đều kiểm tra vậy
    
- Slack: kiểm tra webhook url có hợp lệ không, có tồn tại không
    
- Terraform: có logic nhập env bị thiếu, teraform check không tồn tại nó xóa luôn service aws mail ngoài ý muốn. Vì nó lấy cấu hình triển khai replace môi trường, khi không tồn tại nó loại bỏ service đó khỏi state và replace aws -> mất service mail ngoài mong muốn. Nó ko hiểu .env, cần custom chức năng tương tự .env, đó là clone ra example để người khác tự điền key.
    
- Cấu hình môi trường env, thường clone tạo example để commit, loại bỏ ghi nhận commit file env, mục đích người khác có thể custom setup riêng. Ai deploy thì gửi env riêng để bảo mật,
    
- Lambda cũng dùng biến môi trường, nhưng nó hiển thị trực tiếp trong console và API, để bảo mật người ta dùng service riêng chứa env như SSM, nó colstart an toàn ko log lại thông tin nhạy cảm khi runtime mà vẫn nạp đủ thông tin connect .env
    
- UI test các case: reload, close tab or browser, nghẽn mạng, back or next, truy cập url thẳng
    
- Tránh public địa chỉ, port để tránh spam
    
- Một số trường hợp xóa mềm or đổi status là invalid. Query truy vấn thường phải lọc dữ liệu này ra. Nên kiểm tra index một số chức năng thêm điều kiện lọc này vào ngay trong index để search nhanh hơn, vì lúc lưu index sẽ chỉ lưu record hợp lệ dùng cho chức năng cần filter index đó. Cần cân nhắc cho case cụ thể,
    
- Cache thường đặt khóa id + updated_at. khi record đó thay đổi updated_at thay đổi theo -> cache refresh. Ví dụ case table liên kết trung gian, thằng trung gian thay đổi, còn thằng bị liên kết không thay đổi -> cache không thay đổi. Như thay đổi liên kết hình ảnh vẫn hiển thị hình ảnh cũ.
    

  
  
  
  

- Code quality & correctness
    

- Kiểm tra đầy đủ type, ko chỉ dựa vào test or build
    
- Kiểm tra cả case lỗi, dữ liệu ko hợp lệ, response bất thường, giả các case lỗi bất thường bên thứ ba (service aws, mail, api,...)
    
- phân biệt lỗi client, server và upstream service
    
- Validate đầy đủ dữ liệu trả về, ko chỉ http status or field thủ công
    
- ko xử lý lỗi upstream thành lỗi input cho người dùng
    
- Check dependency ko liên quan, tránh nâng cấp ngoài phạm vi công việc
    
- Đánh giá ảnh hưởng dependency upgrade ảnh hưởng đến UI, logic và tương thích đang có
    

- Security & abuse prevention
    

- Check đường dẫn truy cập trực tiếp có thể bypass proxy, gateway, middleware
    

  
  
  

Review trong và sau khi coding

- Coding convention: quy định cấu trúc, thứ tự, quy ước, có thể tìm hiểu các tiêu chuẩn dành cho mỗi công nghệ. Nó có thể được cài đặt tool, package, extension, IDE để trong quá trình thực hiện sẽ thông báo lỗi
    

- Source tree: Thứ tự import, khai báo, export, sắp xếp phạm vi nhiệm vụ
    
- Document tree
    
- Naming: quy ước tên file, folder, function, variable, const, class. interface, enum
    
- Comment ngắn gọn, trọng tâm, ko cần mô tả cho code đã tường minh, ko mô tả cho framework or tool or package đã có, có thể một số công nghệ cần comment input output return
    
- Note comment TODO cho công việc quan trọng cần làm trong tương lai
    
- Format, encode, indent, khoảng trắng, xuống dòng, newline cuối file
    
- import, export, tạo file or folder or function or const or variable thừa không sử dụng
    
- Xác lập phạm vi sử dụng: public, private, protected
    
- Quy chuẩn định nghĩa sử dụng common các loại: validate, error handling (page lỗi, notification, nội dung, code, status, loging), exception, transaction, authen, author, message, const or enum, notification, loging, secrets, env, storage media, mail, api thứ ba, history, schema, response, slug
    
- Type: ĐỊnh nghĩa safety, type tránh any ko căn cứ
    
- folder/file/class/function/variable: phân chia trách nghiệm, độ dài
    
- Ko hardcode string, number,...
    

- Kiểm tra tự động: Tool, extension, lint, formatter, compiler, type check, test, build,  IDE, security scan, spell checker, sonarQube,... phát hiện lỗi cú pháp, lỗi tiềm ẩn, code duplicate, vi phạm chuẩn và lỗ hổng
    

- Ví dụ IDE vscode cần mở file thì các extension mới quét được, nên lúc check thủ công hoặc AI thì yêu cầu mở file rồi check và fix nếu có cảnh báo
    
- Cái này cần tạo CI/CD đồng bộ, clear cache, build, migrate, run. Như thiết lập cho môi trường mới hoàn toàn để check nó có tương thích không, trước khi qua bước tiếp theo
    

- Thủ công or tool: 
    

- Type, test, validate: Case thành công, thất bại, input or output sai, dữ liệu không hợp lệ, response bất thường
    
- Dependency upgrade ảnh hưởng UI, logic, tương thích
    
- Truy cập trực tiếp bypass proxy, gateway, middleware
    
- Rate limit ảnh hưởng người dùng không
    
- Xác định điểm có thể spam, abuse or DoS
    
- Push thông tin nhạy cảm or có trong log không
    
- security
    
- hiệu năng
    
- cách sắp xếp sử dụng common
    
- tối ưu các logic xử lý
    
- thừa, trùng, sai tên, logic sai
    
- sai tài nguyên môi trường sử dụng
    
- đa thiết bị
    
- đa môi trường OS
    
- SEO
    
- performance
    

- Compare document: phát hiện lỗi logic, thiết kế, những rủi ro công cụ tự động ko nhận dạng được. Có lẽ cần AI và review thủ công. Phạm vi là trong các thay đổi, đầu tiên nạp ngữ cảnh, phân tích rủi ro, nên kịch bản kiểm tra thực tế
    

  
  

trước khi thực hiện thì quy định chung khuôn mẫu, sau đó bắt đầu dự án lấy chúng ra làm checklist đối chiếu công nghệ hiện tại để thiết lập từng thể loại tương ứng với công nghệ đó cho phù hợp. Cả document nữa, để khi làm việc focus vào bộ tài liệu và công cụ đặc thù cho dự án đó thôi

  

Document

- Cần readme và source tree link tới các tài liệu liên quan và chúng liên kết với nhau khi cần sử dụng ví dụ: nạp ngữ cảnh tài liệu, thực hiện review coding, thực hiện coding, thực hiện testing,... dựa theo liên kết để nạp các yêu cầu cần thiết, tạo thành checklist để thực hiện, ghi lại kết quả thực hiện, đánh dấu tiến độ, tổng hợp vấn đề.
    

  
  

Git hook

- Setup repo
    
- Branch name
    
- left-hook
    
- Pre-commit
    
- Commit
    
- pre-push
    
- CI/CD: Giả lập chạy trên máy cá nhân tránh hao hụt action runner, check git leak
    
- AI Review
    
- Review approve
    
- Pull request
    

- Cập nhật document, readme
    
- Title: là commit
    
- Mô tả pull request
    
- Đổi status thành draft để confirm trước khi gửi review approve
    
- Assign, gắn tag nếu có
    
- Trỏ merge đúng branch
    
- Check coi có conflict không thì pull, merge và fix conflict đó để tạo pull request
    

  

Deploy

- Có thể cùng lúc có nhiều người deploy, cần setup key status trên môi trường deploy đó bằng lock, gửi lock id nên, trên môi trường đó check và lock id mới nhất và reject lock id cũ hơn. Cái nào cũ hơn thì thông báo user biết để stop. Sau khi deploy hoàn thành or thất bại phải dừng lại, thì return và bỏ lockid, để người khác deploy.
    
- Verify đúng cấu hình, đúng môi trường, trước khi deploy: Lưu trữ trên cloud or tự nạp thủ công cần kiểm tra tồn tại, hợp lệ, còn hoạt động. Tránh rác, quyên nhập. Khiến logic step bỏ qua, nhảy cóc step -> phiên bản deploy bị thiếu or lỗi. Ví dụ: quyên cấu hình key, link connect api bên thứ 3 bị fail, email thay đổi,... Giải pháp lưu env config ở hosting or service aws chuyên về lưu secret config, khi thay đổi config thì replace done rồi mới deploy. Nếu case deploy thủ công, cần compare env với env example để check key coi cái nào chưa điền, key nào bị trống,... Nếu có thì stop lại, thông báo cho user deploy vấn đề để đảm bảo cập nhật config trước khi deploy. Deploy đúng cấu hình môi trường.
    
- Triển khai infrastructure có thể dính state, cache khởi tạo cho môi trường đó. Ví dụ nạp file env vào state or cache. Có người mới push thông số mới vào env example, vì điền trực tiếp lộ key config, người khác pull về quyên cập nhật, deploy lỗi lên bị sai or thiếu cấu hình. Vì vậy, cần pull về, đối chiếu, điền tham số mới như: key, secret nào đó chẳng hạn. Cần có check và stop gửi notification để user lúc đó update trước khi thực hiện
    
- Kiểm tra branch đang deploy có phải branch chính không ? Tránh branch vớ vẩn deploy lên
    
- Kiểm tra origin head coi commit hiện tại mới nhất không ? Tránh deploy commit cũ
    
- Check coi có: conflict, đang có status change, so khớp head hiện tại với remote origin head có tương tự nhau không, có nhiều ít commit với head origin không... Trước khi deploy. Tránh deploy branch trong trạng thái chưa ổn định nhất, tránh lệch commit ví dụ ai đó mới merge code mới ngay trong lúc deploy
    
- Chạy các bước kiểm tra
    

- install package or update: Để package luôn mới nhất, tránh push package vá lỗ hổng or thay đổi tính năng -> lỗi không tương thích với code (trên package mới), lỗ hổng theo version cũ vẫn còn
    
- lint
    
- test
    
- build
    
- Route
    
- mapping
    
- migrate
    
- seeder
    
- import, export, backup
    
- security
    

- Upload lên kho chứa
    
- Smoke test (kiểm tra môi trường đó có sống hay die)
    

- Pass thì tạo tag live cho commit và branch đó. Ko chắc ăn lắm, nếu done thì clear cache một số phần để nó cache lại mới hơn, các thành phần bị ảnh hưởng.
    
- Fail thì rollback về tag live trước đó
    

- Viết readme, tài liệu đảm bảo: người, môi trường thực hiện cũ hoặc mới. Thực hiện theo tài liệu hướng dẫn không bị lỗi. Cover được cả 2
    
- Tạo sandbox giả lập môi trường local, kiểm tra prod thực tế có bị vấn đề gì
    
- verify lại thứ tự các step đúng chưa, hợp lý chưa. ví dụ build xong mới deploy. Có lỗi cần stop, có lỗi cần rollback, có lỗi cần thông báo thôi,
    
- Triển khai deploy or khởi tạo config or infrastructure: Cần kiểm tra nếu replace thì cần backup lại và rollback khi lỗi. Có cái cần clear trước khi thực hiện vì nó check tồn tại rồi nó bỏ qua ko replace khiến lỗi thời or báo lỗi không thực hiện được
    

  

Các loại deploy

- Blue green: mỗi lần deploy một phiên bản mới, tồn tại song song với phiên bản cũ. Nếu pass mọi thứ thì switch qua phiên bản mới để sử dụng chính
    
- Rollback: Deploy code lên -> prod dùng code mới luôn (có thể lỗi or ko). Sau đó run test, nếu thành công thì tạo tag (tag này đánh dấu trên git history là bản chính). Nếu fail rollback, nó tìm và checkout tag bản chính (bản cũ chạy ổn định trước đây) và chạy deploy lại. Quá trình run nếu lỗi nó thông báo lệnh chạy rollback trên CLI luôn để chạy lại.
    
- Tự khôi phục ZIP: trước khi deploy download và zip bản cũ lại dự phòng. deploy mới -> code replace toàn bộ môi trường hiện tại (có thể chứa code lỗi), sau đó test fail thì deploy lại bản zip.
    
- Version alias để chuyển: bản chính thức dùng phiên bản cũ. Khi deploy chúng tạo phiên bản mới. Nếu pass thì đánh dấu phiên bản mới là bản chính, không thì không làm gì cả. Nó đóng gói cấu hình 1 bản và không thay đổi (như bản env riêng). Đổi ENV không có tác dụng cho bản mới, do đó đổi ENV cần deploy lại. Giá trị trong SSM ko bị đóng băng, lambda đọc lúc cold start.
    

  

Đồng bộ dữ liệu

- Clone source về. Lên checklist sync các tài liệu or làm theo hướng dẫn đề xuất cài đặt các package, extension, viết rule, hook,... đặc thù cho dự án đó. Mỗi dự án có bộ công cụ, tài liệu, tài nguyên khác nhau, khi làm việc chỉ làm việc trong phạm vi dự án đó thôi. Lên plan để confirm rồi mới thực hiện.
    
- Sync config IDE, extension,...
    
- Collect logic, thông tin của dự án tạo document, rule, hook riêng, nếu conflict cần trình bày các thay đổi để confirm thực hiện và có loại bỏ thay đổi commit or custom riêng để sử dụng
    
- Viết work, map tree làm overview, liên kết thông tin với nhau. Lấy dữ liệu liên quan khi cần để tránh các thay đổi ảnh hưởng nơi khác
    
- Phân chia vai trò, nhiệm vụ, reference đến tài liệu cần thiết cho từng công việc cụ thể và chỉ focus công việc đó. Ví dụ: code, test, review, commit, update tài liệu, deploy,...
    
- Khi làm việc yêu cầu tạo markdown, lên plan thực hiện, đọc overview để lấy reference tham chiếu đến tài liệu, công cụ cần thiết vừa đủ để thực hiện. Confirm rồi làm, làm đến đâu đánh dấu tiến độ, issue và fix đến đó. Sau khi done toàn bộ, tự review lại và clear để hoàn thành ticket
    
- Mỗi khi thực hiện thay đổi update lại thành phần liên quan: document, hook, test,...
    
- Có cái nào hay note lại để update tài liệu OB sau
    
- Note tài liệu AI: kết luận có bằng chứng, không đoán, không hiểu thì hỏi để confirm, ko đọc lướt, không bịa chuyện. Nói chuyện đơn giản, dễ hiểu, trọng tâm bằng tiếng Việt. Không overengineer, ko làm phức tạp hóa vấn đề, thực hiện với giải pháp đơn giản nhất. Không phản hồi chung chung, cần báo cáo khách quan, đúng phạm vi, nghi vấn, cái gì chưa làm,
    
- Mỗi công việc cần session riêng làm việc độc lập, nạp ngữ cảnh đủ để làm
    

  
  
  

Cải thiện SEO 

- Bỏ CSS chặn render: tải trực tiếp font, icon về sử dụng thay vì connect qua bên khác bị gián đoạn đường truyền chẳng hạn làm chậm website
    
- Loại bỏ những thứ không sử dụng: như font, hình ảnh, logic, tính năng custom package, thư viện hoặc bất cứ thứ gì đi kèm mà không sử dụng.
    
- Giảm khối lựơng media: giảm chất lượng, chuyển đổi định dạng thân thiện web app hay định dạng tối ưu hơn, kích thước hình ảnh tối thiểu
    
- Chỉnh sửa màu sắc, bố cục UI/UX dễ nhận biết, phổ biến, thông dụng hơn, dễ dùng hơn - trường hợp thay đổi path route URL, cần giữ lại hỗ trợ URL cũ để điều hướng URL path mới, tránh trường hợp link cũ trên browser, hoặc user lưu ở đâu đó khi truy cập lại -> 404 vì url đó không tồn tại. một thời gian sau đo lường truy cập cân nhắc loại bỏ nếu không còn ai sử dụng nữa.
    

  

Check bị giám sát

- kiểm tra công ty nắm giữ thông tin gì của cá nhân, họ theo dõi nhân viên của mình như thế nào ?
    
- làm sao check được họ đang theo dõi mình, họ kiểm soát những gì ? máy công ty cấp, làm sao
    
- kiểm tra được họ cài đặt hay công cụ theo dõi gì ? chat history trên nền tảng ví dụ slack
    
- họ có thể kiểm tra kiểm soát đọc thông tin gì những đâu ? như hiện tại tôi có thể hiểu họ kiểm tra tiến độ, nội dung công việc báo cáo hàng ngày, git history, họ có thể check từng thiết bị wifi của công ty coi thử truy cập những thông tin gì, về máy tính có phần mềm log theo dõi nào không thì không biết, kiểm tra bị theo dõi những gì ? kiểm tra thế nào ? làm sao tránh bị theo dõi đời tư cá nhân, máy tính có vẻ gắn định vị họ có thể coi thông tin địa chỉ, thông tin cá nhân cung cấp họ biết thông tin về cá nhân, về tinh thần cảm xúc họ sẽ có bài test để kiểm tra và đánh dấu lại từng cá nhân thông qua công việc.
    
- Như vậy thông qua tìm hiểu công ty đưa cho bản thân thứ gì, chúng đều được giám sát mọi thứ, kể cả note, mở note tạm thời không lưu trữ thông qua các công cụ giám sát bàn phím, màn hình,... nền tảng chat họ đưa có thể đọc mọi cuộc hội thoại miễn là trong workspace của công ty, vì họ trả tiền cho nền tảng để thực hiện việc đó. khi truy cập wifi công ty nó sẽ biêt được thiết bị sử dụng, truy cập gì những đâu, ở nhà hay ở đâu bất cứ khi nào dùng cái gì liên quan đến công ty nên thực hiện cô lập phạm vi lại tránh sử dụng bất cứ thứ gì của công ty để thu thập dữ liệu của nhân viên.
    

  

Các thể loại tiếng Nhật 

- Các loại chữ
    

- Hiragana: Từ thuần Nhật
    
- Katakana: Từ ngoại lai, từ mượn
    
- kanji: Chữ hán - Romaji: Chữ Latin, dùng biểu diễn cách đọc or nhập liệu
    

- Các kiểu kích thước:
    

- Full-width: Chữ to, Có khoảng cách với xung quanh
    
- Half-width: Chữ bình thường, Không có khoảng cách xung quanh
    
- Một số thể loại viết theo kiểu từng loại chữ
    

- Cách xử lý
    

- Chuẩn hoá kí tự: Sử dụng unicode Normalization, thường là KFKC, thống nhất một số dạng ký tự. Ví dụ bỏ khoảng cách xung quanh, chữ to chữ bé về chữ bình thường, một số kí hiệu thành chữ latin, một số từ nối viết thành từ cách biệt từng chữ dễ đọc dễ nhìn hơn. Tuy nhiên, nó không tự động chuyển loại chữ này thành chữ khác.
    
- Chuẩn hoá cách viết: chuyển đổi hira và kata về một dạng normal kana. Nhưng cách này thay đổi kí tự ban đầu. Cân nhắc sử dụng để tránh mất dữ liệu ban đầu
    
- Chuẩn hoá cách đọc: Chữ kanji có nhiều cách đọc khác nhau vì nó có nhiều ý nghĩa, hàm ý,... khác nhau nên dùng các công cụ để phân tích ngữ nghĩa đổi qua loại chữ để đọc. Giống kiểu kanji như ca dao tục ngữ có thể có nhiều nghĩa nên có công cụ phân tách ra từng ngữ cảnh đoạn văn dài để dễ hiểu hơn vậy.
    

- Xử lý lưu trữ và tìm kiếm chuỗi tiếng Nhật:
    

- Họ nhập gì thì lưu đó
    
- Tạo column riêng để vừa chuẩn hoá lại kí tự trước đó họ nhập, dễ tìm kiếm và sử dụng sau này. Mỗi lần thay đổi dữ liệu hoặc search đều phải lấy thông tin, format, lưu lại index để search cho dễ 
    

- Xử lý tìm kiếm theo từ và nội dung
    

- bằng cách Morphological analysis / Word segmentation. cái này hơi phức tạp Xử lý tìm kiếm tag và autocomplete
    
- Reading / Synonym search: triển khai mất thời gian 
    

- Cách lưu trữ và search: lưu mọi kí tự người dùng nhập. Tạo column nơi lưu trữ thông tin được chuẩn hoá (in hoa or in thường, bỏ dấu câu, khoảng trắng, icon..) để thuần text search cho dễ. dùng các cấu trúc dữ liệu, công cụ, index, phân tách, search ví dụ: trigram, GIN,
    

  
  

rõ ràng trong cuộc sống, mỗi ngành nghề, sự kiện, sự vật sự việc đều ẩn chứa các thủ đoạn tinh vi. Nó có thể núp bóng sau thứ gì đó để thúc đẩy các hành vi của người khác, thực hiện theo mong muốn của họ.

- Ví dụ mua bán hàng hóa: 
    
- Tuyển dụng: 
    
- Truyền thông bẩn
    
- Tin quảng cáo, hoặc thông tin xuất hiện
    
- dùng áp lực nhóm, mà nhóm đó cùng 1 giuộc
    
- Phao tin ẩn danh
    
- Đạo đức giả, gây dựng hình ảnh uy tín
    

Dấu hiệu, bản thân có những thay đổi cảm xúc, dẫn dắt thay đổi suy nghĩ, bị gây chú ý, bị tác động thôi thúc làm điều gì đó bản thân trước đó chưa từng nghĩ đến, hoặc định hướng suy nghĩ, trong thời gian và nhận thức chưa đầy đủ để đưa ra quyết định cuối.

Cần thận trọng và dành nhiều thời gian hơn một chút để khám phá, bình thản cân nhắc trước khi quyết định cuối, giảm rủi do đi nhiều

- Vấn đề là nó có rủi do cho chính người tạo ra chúng khi bị phanh khui ý đồ. Người đơn giản người ta sẽ ko có quá nhiều thứ để mất, như vậy để đảm bảo lợi ích sẽ cần số lượng nhiều. Người có gì đó như tiền bạc, kinh nghiệm, nhận thức hơn, họ sẽ cẩn trọng và tránh xa, như vậy mất cơ hội gắn kết. Khi ai cũng biết thì sẽ mất tất cả vì người đơn giản là người dễ có niềm tin bất diệt đúng or sai, ủng hộ hết mình or ko bao giờ quay lại.
    
- Để sửa sai khi phanh khui, họ cần ẩn danh bằng một thời gian or danh tính mới or xuất phát điểm mới. Họ sẽ cố che dấu đi điều đó, như vậy khi tìm hiểu cần tìm hiểu sâu và kĩ hơn trong các vấn đề quan trọng, cần thời gian, hoàn cảnh và nhiều yếu tố để dự đoán phần nào được một vấn đề sẽ đi đến đâu.
    

  
  

- chức năng slug url: để quản lý nội dung url có thể tuỳ chỉnh người ta, tạo ra một định nghĩa đó là slug. Nó như 1 chuỗi để hiển thị trên URL.  
    Trong quá trình quản lý, ví dụ một bài viết xuất bản. Người khác copy link bài viết đó để share. Sau đó thì người quản lý thực hiện thay đổi slug làm cho link cũ (chứa slug trong link thay đổi) bị thay đổi. Dẫn tới link share bị die do không tồn tại, người khác không thể truy cập được nữa.  
    Để xử lý vấn đề này, có một số cách:
    

- Tạo history slug, lưu lịch sử link và id của bài viết đó lại mỗi khi thay đổi. Mỗi lần truy cập sẽ thực hiện tính toán trong history, nếu là link cũ thì lấy id, select coi link mới là gì, sau đó redirect link. Nếu không có link cũ thì nó redirect link theo request. Nhưng cần chặn link mới được tạo trùng khớp với link cũ, để tránh bị duplicate link. Sau một thời gian số link tăng dần nên mà rủi do để quản lý và clear link cũ, được cái có thể thu hồi khi cần thiết. Cần unique ở cả 2 nơi: hiện tại + history để url unique.
    
- Tạo link theo ID: đơn giản hiệu quả, chỉ cần id ko bị disable or delete. luôn sử dụng được, có điều url trông không thân thiện với người đọc thôi.
    
- Tạo link đính kèm thêm id ở: đầu | đuôi | đâu đó ở giữa có format (cấm đặt trùng). Verify bằng cách lấy id trong link đó để truy cập. Cần unique id khi tạo tránh trùng id.
    
- Tạo link kết hợp: Tạo slug cho đặt thoải mái, đồng thời đính kèm một format id sau cùng or đầu tiên + chuỗi mã hoá (slug + id + key bí mật). khi truy cập thì lấy slug + id + key bí mật gen lại và so khớp với chuỗi bí mật trong url. Nếu pass coi như url không bị giả mạo làm giả để truy câp thông tin, sau đó mới theo rule lấy id trong url đó để truy cập bài viết or link nào đó. Như vậy id đó có thể thay đổi slug thoả mái không lo nghĩ. Mà vẫn bảo mật, không phải lưu trữ quản lý, có điều mỗi request cần thêm logic verify lại. Cần unique id khi tạo slug để tránh trùng id.
    



**