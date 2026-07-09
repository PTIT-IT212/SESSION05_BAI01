# BÀI 1: Phân tích & Lựa chọn Prompt tính thuế TNCN lũy tiến

## 1. Đáp án lựa chọn

**Chọn phương án B.**

Phương án B là prompt tối ưu nhất vì nó không chỉ yêu cầu AI viết code, mà còn định nghĩa rõ vai trò, bối cảnh, ràng buộc kỹ thuật, dữ liệu đầu vào, quy trình phân tích và yêu cầu kiểm thử bằng ví dụ cụ thể trước khi sinh mã nguồn.

## 2. Vì sao phương án B tối ưu nhất

Phương án B phù hợp với kỹ thuật suy luận theo các bước vì bắt AI phải phân tích bài toán trước khi viết code. Với bài toán tính thuế TNCN, nếu AI viết code ngay, lỗi rất dễ xảy ra ở các điểm như ranh giới bậc thuế, phần thu nhập tính cho từng bậc, cách trừ giảm trừ gia cảnh, cách xử lý bảo hiểm và sai số làm tròn tiền tệ.

Prompt B có đầy đủ 5 thành phần quan trọng của một prompt tốt:

| Thành phần | Thể hiện trong phương án B |
|---|---|
| Vai trò | Java Developer chuyên nghiệp kiêm chuyên gia tài chính |
| Nhiệm vụ | Viết class Java tính thuế TNCN lũy tiến |
| Bối cảnh / dữ liệu | Có giảm trừ bản thân, người phụ thuộc, bảo hiểm và biểu thuế 7 bậc |
| Ràng buộc | Java 17, dùng BigDecimal để tránh sai số tiền tệ |
| Định dạng đầu ra | Phân tích từng bước, dry-run, sau đó sinh mã nguồn hoàn chỉnh |

Điểm mạnh quan trọng nhất của phương án B là yêu cầu dùng `BigDecimal`. Trong các bài toán tiền tệ, dùng `double` hoặc `float` có thể gây sai số do biểu diễn số thực nhị phân. Ngoài ra, prompt B còn chỉ rõ từng bậc thuế nên AI không cần tự suy đoán dữ liệu pháp lý, từ đó giảm nguy cơ sinh sai biểu thuế.

## 3. Lý do loại trừ các phương án còn lại

### Phương án A

Prompt A quá ngắn và mơ hồ. Cụm từ “theo biểu thuế Việt Nam hiện hành” có thể khiến AI tự suy đoán dữ liệu, trong khi AI có thể dùng thông tin cũ hoặc không thống nhất. Prompt này cũng không yêu cầu dùng `BigDecimal`, không yêu cầu dry-run, không nêu rõ công thức giảm trừ và không kiểm soát lỗi ở ranh giới bậc thuế.

Nguy cơ khi dùng phương án A:

- AI có thể dùng `double` gây sai số tiền tệ.
- AI có thể áp dụng sai biểu thuế hoặc dùng công thức rút gọn không giải thích.
- Không có bước kiểm tra bằng ví dụ cụ thể.
- Không có yêu cầu xử lý trường hợp thu nhập tính thuế nhỏ hơn hoặc bằng 0.

### Phương án C

Phương án C tập trung sai trọng tâm. Bài toán tính thuế lũy tiến không phải bài toán cần tối ưu hiệu năng bằng Java Stream song song. Việc dùng parallel stream cho vài bậc thuế là không cần thiết, làm code khó đọc và có thể tăng nguy cơ sai logic.

Nguy cơ khi dùng phương án C:

- Ưu tiên hiệu năng thay vì độ chính xác.
- Dễ làm phức tạp hóa bài toán đơn giản.
- Không đề cập giảm trừ gia cảnh, bảo hiểm, kiểu dữ liệu tiền tệ.
- Không có dry-run để kiểm chứng kết quả.

## 4. Phân tích thuật toán theo prompt tối ưu

Công thức tổng quát:

```text
Bảo hiểm bắt buộc = Tổng thu nhập × tỷ lệ bảo hiểm
Giảm trừ gia cảnh = 11,000,000 + số người phụ thuộc × 4,400,000
Thu nhập tính thuế = Tổng thu nhập - Bảo hiểm bắt buộc - Giảm trừ gia cảnh
```

Nếu thu nhập tính thuế nhỏ hơn hoặc bằng 0 thì thuế TNCN bằng 0.

Thuế được tính theo từng phần của thu nhập nằm trong mỗi bậc:

| Bậc | Khoảng thu nhập tính thuế | Thuế suất |
|---|---:|---:|
| 1 | Đến 5,000,000 | 5% |
| 2 | Trên 5,000,000 đến 10,000,000 | 10% |
| 3 | Trên 10,000,000 đến 18,000,000 | 15% |
| 4 | Trên 18,000,000 đến 32,000,000 | 20% |
| 5 | Trên 32,000,000 đến 52,000,000 | 25% |
| 6 | Trên 52,000,000 đến 80,000,000 | 30% |
| 7 | Trên 80,000,000 | 35% |

### Dry-run ví dụ

Dữ liệu:

```text
Tổng thu nhập: 30,000,000 VND
Số người phụ thuộc: 1
Bảo hiểm: 0%
```

Tính toán:

```text
Giảm trừ bản thân = 11,000,000
Giảm trừ người phụ thuộc = 1 × 4,400,000 = 4,400,000
Bảo hiểm = 0
Thu nhập tính thuế = 30,000,000 - 11,000,000 - 4,400,000 = 14,600,000
```

Thuế từng bậc:

```text
Bậc 1: 5,000,000 × 5% = 250,000
Bậc 2: 5,000,000 × 10% = 500,000
Bậc 3: 4,600,000 × 15% = 690,000
Tổng thuế = 1,440,000 VND
```

## 5. Mã nguồn Java hoàn chỉnh

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Objects;

public class PersonalIncomeTaxCalculator {

    private static final BigDecimal PERSONAL_DEDUCTION = new BigDecimal("11000000");
    private static final BigDecimal DEPENDENT_DEDUCTION = new BigDecimal("4400000");
    private static final BigDecimal DEFAULT_INSURANCE_RATE = new BigDecimal("0.105");

    private static final TaxBracket[] TAX_BRACKETS = {
            new TaxBracket(new BigDecimal("5000000"), new BigDecimal("0.05")),
            new TaxBracket(new BigDecimal("10000000"), new BigDecimal("0.10")),
            new TaxBracket(new BigDecimal("18000000"), new BigDecimal("0.15")),
            new TaxBracket(new BigDecimal("32000000"), new BigDecimal("0.20")),
            new TaxBracket(new BigDecimal("52000000"), new BigDecimal("0.25")),
            new TaxBracket(new BigDecimal("80000000"), new BigDecimal("0.30")),
            new TaxBracket(null, new BigDecimal("0.35"))
    };

    public BigDecimal calculateTax(BigDecimal grossIncome, int numberOfDependents) {
        return calculateTax(grossIncome, numberOfDependents, DEFAULT_INSURANCE_RATE);
    }

    public BigDecimal calculateTax(BigDecimal grossIncome,
                                   int numberOfDependents,
                                   BigDecimal insuranceRate) {
        validateInput(grossIncome, numberOfDependents, insuranceRate);

        BigDecimal insuranceAmount = grossIncome.multiply(insuranceRate);
        BigDecimal familyDeduction = PERSONAL_DEDUCTION.add(
                DEPENDENT_DEDUCTION.multiply(BigDecimal.valueOf(numberOfDependents))
        );

        BigDecimal taxableIncome = grossIncome
                .subtract(insuranceAmount)
                .subtract(familyDeduction);

        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO.setScale(0, RoundingMode.HALF_UP);
        }

        return calculateProgressiveTax(taxableIncome)
                .setScale(0, RoundingMode.HALF_UP);
    }

    private BigDecimal calculateProgressiveTax(BigDecimal taxableIncome) {
        BigDecimal totalTax = BigDecimal.ZERO;
        BigDecimal previousLimit = BigDecimal.ZERO;

        for (TaxBracket bracket : TAX_BRACKETS) {
            BigDecimal upperLimit = bracket.upperLimit();
            BigDecimal taxableInCurrentBracket;

            if (upperLimit == null) {
                taxableInCurrentBracket = taxableIncome.subtract(previousLimit);
            } else {
                BigDecimal bracketWidth = upperLimit.subtract(previousLimit);
                BigDecimal remainingIncome = taxableIncome.subtract(previousLimit);
                taxableInCurrentBracket = remainingIncome.min(bracketWidth);
            }

            if (taxableInCurrentBracket.compareTo(BigDecimal.ZERO) <= 0) {
                break;
            }

            totalTax = totalTax.add(taxableInCurrentBracket.multiply(bracket.rate()));

            if (upperLimit == null || taxableIncome.compareTo(upperLimit) <= 0) {
                break;
            }

            previousLimit = upperLimit;
        }

        return totalTax;
    }

    private void validateInput(BigDecimal grossIncome,
                               int numberOfDependents,
                               BigDecimal insuranceRate) {
        Objects.requireNonNull(grossIncome, "Gross income must not be null");
        Objects.requireNonNull(insuranceRate, "Insurance rate must not be null");

        if (grossIncome.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Gross income must not be negative");
        }

        if (numberOfDependents < 0) {
            throw new IllegalArgumentException("Number of dependents must not be negative");
        }

        if (insuranceRate.compareTo(BigDecimal.ZERO) < 0 || insuranceRate.compareTo(BigDecimal.ONE) > 0) {
            throw new IllegalArgumentException("Insurance rate must be between 0 and 1");
        }
    }

    private record TaxBracket(BigDecimal upperLimit, BigDecimal rate) {
    }

    public static void main(String[] args) {
        PersonalIncomeTaxCalculator calculator = new PersonalIncomeTaxCalculator();

        BigDecimal tax = calculator.calculateTax(
                new BigDecimal("30000000"),
                1,
                BigDecimal.ZERO
        );

        System.out.println("Tax = " + tax + " VND");
    }
}
```
