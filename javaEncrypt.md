```
import java.security.*;
import javax.crypto.*;
import javax.crypto.spec.SecretKeySpec;
public class EncryptionUtil{
    /*
    public static byte[] encrypt(String content, String password,String algorithmName) {
        try {
            KeyGenerator kgen = KeyGenerator.getInstance(algorithmName); //KeyGenerator提供（对称）密钥生成器的功能。使用getInstance 类方法构造密钥生成器。
            SecureRandom random = SecureRandom.getInstance("SHA1PRNG");
            random.setSeed(password.getBytes());
            kgen.init(128, random);//使用用户提供的随机源初始化此密钥生成器，使其具有确定的密钥大小。
            SecretKey secretKey = kgen.generateKey();
            byte[] enCodeFormat = secretKey.getEncoded();
            SecretKeySpec key = new SecretKeySpec(enCodeFormat, algorithmName);//使用SecretKeySpec类来根据一个字节数组构造一个 SecretKey,，而无须通过一个（基于 provider 的）SecretKeyFactory.
            Cipher cipher = Cipher.getInstance(algorithmName);// 创建密码器   //为创建 Cipher 对象，应用程序调用 Cipher 的 getInstance 方法并将所请求转换 的名称传递给它。还可以指定提供者的名称（可选）。
            byte[] byteContent = content.getBytes();
            cipher.init(Cipher.ENCRYPT_MODE, key);// 初始化

            long startTime=System.currentTimeMillis();
            byte[] result = cipher.doFinal(byteContent); //按单部分操作加密或解密数据，或者结束一个多部分操作。数据将被加密或解密（具体取决于此 Cipher 的初始化方式）。
            long endTime = System.currentTimeMillis();
            System.out.println("the encrypt time is"+(endTime-startTime)+"ms");

            System.out.println("加密后："+result);
            return result; // 加密
        } catch (NoSuchAlgorithmException e) {
            e.printStackTrace();
        } catch (NoSuchPaddingException e) {
            e.printStackTrace();
        } catch (InvalidKeyException e) {
            e.printStackTrace();
        } catch (IllegalBlockSizeException e) {
            e.printStackTrace();
        } catch (BadPaddingException e) {
            e.printStackTrace();
        }
        return null;
    }*/
    public static byte[] encrypt(String content, String password, String algorithmName) {
        try {
            byte[] enCodeFormat = password.getBytes();
            SecretKeySpec key = new SecretKeySpec(enCodeFormat, algorithmName);//使用SecretKeySpec类来根据一个字节数组构造一个 SecretKey,，而无须通过一个（基于 provider 的）SecretKeyFactory.
            Cipher cipher = Cipher.getInstance(algorithmName);// 创建密码器   //为创建 Cipher 对象，应用程序调用 Cipher 的 getInstance 方法并将所请求转换 的名称传递给它。还可以指定提供者的名称（可选）。
            byte[] byteContent = content.getBytes();
            cipher.init(Cipher.ENCRYPT_MODE, key);// 初始化

            long startTime = System.currentTimeMillis();
            byte[] result = cipher.doFinal(byteContent); //按单部分操作加密或解密数据，或者结束一个多部分操作。数据将被加密或解密（具体取决于此 Cipher 的初始化方式）。
            long endTime = System.currentTimeMillis();
            //System.out.println("the encrypt time is" + (endTime - startTime) + "ms");

            //System.out.println("加密后：" + result);
            return result; // 加密
        } catch (NoSuchAlgorithmException e) {
            e.printStackTrace();
        } catch (NoSuchPaddingException e) {
            e.printStackTrace();
        } catch (InvalidKeyException e) {
            e.printStackTrace();
        } catch (IllegalBlockSizeException e) {
            e.printStackTrace();
        } catch (BadPaddingException e) {
            e.printStackTrace();
        } catch (Exception e) {
            e.printStackTrace();
        }
        return null;
    }
    /*
    public static byte[] decrypt(byte[] content, String password,String algorithmName) {
        try {
            //byte[] content = contentString.getBytes();
            KeyGenerator kgen = KeyGenerator.getInstance(algorithmName);
            SecureRandom random = SecureRandom.getInstance("SHA1PRNG");
            random.setSeed(password.getBytes());
            kgen.init(128, random);
            SecretKey secretKey = kgen.generateKey();
            byte[] enCodeFormat = secretKey.getEncoded();
            SecretKeySpec key = new SecretKeySpec(enCodeFormat, algorithmName);
            Cipher cipher = Cipher.getInstance(algorithmName);// 创建密码器
            cipher.init(Cipher.DECRYPT_MODE, key);// 初始化

            long startTime = System.currentTimeMillis();
            byte[] result = cipher.doFinal(content);
            long endTime = System.currentTimeMillis();
            System.out.println("the decrypt time is"+(endTime-startTime)+"ms");
            return result; // 加密
        } catch (NoSuchAlgorithmException e) {
            e.printStackTrace();
        } catch (NoSuchPaddingException e) {
            e.printStackTrace();
        }catch (InvalidKeyException e) {
            e.printStackTrace();
        } catch (IllegalBlockSizeException e) {
            e.printStackTrace();
        } catch (BadPaddingException e) {
            e.printStackTrace();
        }
        return null;
    }
    */
    public static byte[] decrypt(byte[] content, String password, String algorithmName) {
        try {
            byte[] enCodeFormat = password.getBytes();
            SecretKeySpec key = new SecretKeySpec(enCodeFormat, algorithmName);
            Cipher cipher = Cipher.getInstance(algorithmName);// 创建密码器
            cipher.init(Cipher.DECRYPT_MODE, key);// 初始化

            long startTime = System.currentTimeMillis();
            byte[] result = cipher.doFinal(content);
            long endTime = System.currentTimeMillis();
            //System.out.println("the decrypt time is" + (endTime - startTime) + "ms");
            return result; // 加密
        } catch (NoSuchAlgorithmException e) {
            e.printStackTrace();
        } catch (NoSuchPaddingException e) {
            e.printStackTrace();
        } catch (InvalidKeyException e) {
            e.printStackTrace();
        } catch (IllegalBlockSizeException e) {
            e.printStackTrace();
        } catch (BadPaddingException e) {
            e.printStackTrace();
        } catch (Exception e) {
            e.printStackTrace();
        }
        return null;
    }

    public static void main(String[] args){

        //String content="{%22audioEncoderName%22:%22%22,%22congestionDuration%22:%22%22,%22congestionEndElaspeTime%22:%22%22,%22congestionStartElaspeTime%22:%22%22,%22country%22:%22CN%22,%22encoderBandwidthElaspeTime%22:%22%22,%22encoderBandwidthValue%22:%22%22,%22encoderBitrate%22:%22%22,%22encoderHeight%22:%22%22,%22encoderWidth%22:%22%22,%22frameHostDropCount%22:%22%22,%22frameHostFPS%22:%22%22,%22frameHostInterval%22:%22%22,%22frameHostPKTDelayTime%22:%22%22,%22frameHostTotalCount%22:%22%22,%22frameHostTotalDropCount%22:%22%22,%22pingHostAvgTime%22:%22%22,%22pingHostRecvPKTs%22:%22%22,%22pingHostSrvIP%22:%22%22,%22pingHostTransPKTs%22:%22%22,%22reconnectResult%22:%22%22,%22reconnectTimestamp%22:%22%22,%22roomId%22:%221524038053%22,%22upstreamBandwidthElaspeTime%22:%22%22,%22upstreamBandwidthValue%22:%22%22,%22versionName%22:%220.0.0%22,%22videoEncoderName%22:%22%22}";
        String content="{%22audioEncoderName%22:%22%22,%22congestionDuration%22:%22%22,%22congestionEndElaspeTime%22:%22%22,%22congestionStartElaspeTime%22:%22%22,%22country%22:%22CN%22,%22encoderBandwidthElaspeTime%22:%22%22,%22encoderBandwidthValue%22:%22%22,%22encoderBitrate%22:%22768%22,%22encoderHeight%22:%22640%22,%22encoderWidth%22:%22384%22,%22frameHostDropCount%22:%220%22,%22frameHostFPS%22:%220%22,%22frameHostInterval%22:%222000%22,%22frameHostPKTDelayTime%22:%223%22,%22frameHostTotalCount%22:%221%22,%22frameHostTotalDropCount%22:%220%22,%22pingHostAvgTime%22:%22%22,%22pingHostRecvPKTs%22:%22%22,%22pingHostSrvIP%22:%22%22,%22pingHostTransPKTs%22:%22%22,%22reconnectResult%22:%22%22,%22reconnectTimestamp%22:%22%22,%22roomId%22:%221523983084%22,%22upstreamBandwidthElaspeTime%22:%22%22,%22upstreamBandwidthValue%22:%22%22,%22versionName%22:%220.0.0%22,%22videoEncoderName%22:%22OMX.qcom.video.encoder.avc%22}";
        String passwd="12345678123456783";
        //String encryptString = "7f04116eb2993e98688716a889eb805758938eb4093e1b7b7ad7c9f7b60b8936cf2be2f72ca3bb209f260953619b80d626ce7b97ab140d2ce076882bc65f3566ac54f02964c3eee7fb8aafdcdb8f24694ceeb5ac47523d70378e8d83636752a15a2304b517ea53b5187f3cfde360fa782f849d4b597bcbaa2aecc7d3ecb83208d38c9f8ad4eff67d1261bd489b11b7839af5990d8d5f76233c2dbd2462b692e3ce1cecd2f3afefe223cf0eda86968bb08ffb5ff26cd7b8fe419d6f1a40a64f53ab3f1fae1d062034c3ef20b46adb35fdbf7fd21c4e1c45970034bbe6afc91af2b49fea8edf2cd6d457f3f3f074653dc8662e9ade5543c746e2d866a7c8c27b9d629d1645010b3b61a635a5bf69823fd6b2647b8c05c0fc03b0a0cd3dcafe7f4373d47167708d4c68d8b07e61822d1f9697102e2a4aec93f8182196aac4cbc3c5fd0a03061a500c04d7df35c5122a6819da051f15cee87c0ae2017902b947337f136818ec1f400917171941e0038245e3b71a489c2ec580f03b41043a8fab669e51f31bdb1110a4eb1f04836cdc998a4432aa74c87debd0692ed77cad5d54a4c8afcf3daade3a4811a5e6db0b67df7fe94ae6449179c2215d016c33104fe225c79a9e543e3f2200c445a9bc43382f161d13f64b850ae8bceb7d364718971650de11ef2844cc76d1243a1094e0d659d9bfe123700062cc3631a184108d324cc2ad39aef24a9dd46034b7a99c2be87705c7827d44cea0efba4a12220e4cd892c95ca21dfec31381968ad1a17ba56c4bb26adc2411ba6476372892d3a251c896f28d7bfe5d665b3d2c1385d01e1da19ed35f39e96697b29edb55d8977cb0174906e9c001a1a36c63069f573a4db396ab3efe7d020c553be10a0d14d14663548ef5f37c6237dc8249e426a1cb4e5323e7d25289e388a15a0dc989924852dae144cca0666c0d46a4f352a7ce61a7db221e19d6528eb09cf309641731da19ff1a66ae5d909a40b13f87a386f95d753d205c1eecb62dc970150a1989615a93b68957bbdb14623850f0a620b664805b3b58e7036d98caf786474e29330ef61c22c8e708f8468bf54f1f4231a1c2d71b8bf850c881b49fea8edf2cd6d457f3f3f074653dc83567b8b6915cb2f1f76b873a8f62b62da534e4af2d8f2216e84bed5b9c39b703e5560300333b9e7815008d7fbf49a530e33a48d11283be70a08eb6bd4d74532a";
        //String encryptString = "2f53045bd7d40990d9cb41a35d245ce04dbfef98021d480386c103fcbcdea7a291b95a8bd4163fee5177caf16edec14a76ebe79b90f94f990bec3eedfde9505d08526c9c99c54a613d19bc1fda384d5ec7bd3775edd68ff6e406a69f6de3e65def18fd0c2398317487d05565a2c2d373713c44f34edd3495881b251cff60b9d755326762143d3320ea651669babef45e9770b013c5a20bcadb08190a02f3d0d339582a454a9d320713599359ed571e2e62b2768e3640abe61123667433ac4aec67425d8c1e8a74e4435c9074658442f0658e994e6ae2fe98cbe91e9831c79ca2152f2f5e6e6f58d6159234eeb41d78632dd1988fe049c4bcc34589cb1094bd8ff28185800db1a09f3169118d50a76db5a5408eb58f59b4f2cccf49cba4781c33a3439032597ea443148230362cadbe0cd2f543f0ee83dfc80f7c76d923c0ff09c8593c197d1563f53d4c60a4e6a6a1457a098d44e9a59eb3224ff234fcdd54f0ea4a7c6c163b22bd092d80fa63cc96747b627017601c99c2eebfbfef5b7321f6663c2dfd02730c0f34d2ef206e0a0ffc06bec8e1e3d11381aa9c828906142d7ae09a2d48684a0831f79999df06a97a55ad1ffeca7c4ca458cda725e2ed65a1693aa30084bddfc708d7ba82f7ce1365a0c351b383500ea684cef1d6d42ca85957f06b8ce05ed18c2cffa9419e6e09e77890cc1d3d23dc9fc9a97d507154257dd94e320fa6951a2199db727c9a0b13c276f7c8f16f00d7fda1a49f1e5df0de1f5041e0f5c79d8025818633c1d33e4f3e8674e6ac5425b29cf12a7b497a8c72d26a599b263ef6bcc7e7adad03aa3d1d8997bb7d876d1fe371b1546943c24ba99e7ed189d139be0549f9b89e5876b1d998c9d28d28eea640d67f8f294c6ed90bf10f057836a16874ef554ae3568517bc0c87df7ad0aef5fb27d96b6a8983e35eb1bb5641d8d908141457eebf1063f216167505afaf48e2379ec7089860dc9f9464e2cf577b9ce7a5b291e32f69ffe381ce4067f41809e001276665d6f40a3095ce07";
        //String encryptString = "6361bc44dc7bd27b190364a2975d6060e94b7796930c21fa1695bfd34da7f4908e97cc5cf4a799d9230b106b47366e84de7db760faea6d3b8e22e2679268582bd01a7cf6497349b465f665bffdd5e1d1d956f363e0354cf285805da7f55625be00e55eeb85c24bb5b4c57d56f0ef08aba615155b2538ffd60eb1e47f06af032a257a58e0aadf76a22a0bf9cc9d8d563c68a1d49d1618b582377e169370d072fe7d2f366993d0f5cc1b02cb0f51a6ca0bf283c4a3869bd591c133554c12de36f537af17e83603c8b8079d57f7d78ebc1c4568e1388528a9ab5c99856a065da5d2f35421d678bc85552883ef5e01fc76ff82ad3277ee55666805141c9edabb320fc862e351275c99d4a3803659eadddc3f62a94b54b04c4b5a2ae61056596ecb37e1cbf60de4e0007d2faefc04f9880519c21b35836438cd64c3715ca91af133303c787a034b42d8b2cfbea2a6dc2a45ec0938ddf29d7eadb2ecd62d9257e118e39d8731247fcd9643b39626d2bc52a610bbda59995709ce633eefa5c3c627a5616e3255c2098bc6574de5789322b29f14e1cedbb4732aa9161d288726b34eb8a9b3f3dfc94390d0298246ce5d297bf21119b9820d03c9050fd5ef40d3e69ee2e913b3ce014ca039c50b221dd6081aeec0f522aacd22421b67aca58fedcc151b64cbee5ec1575bf12d7aa0a82b44540db4701f51d91aa2ee38d6f6239945b40bb9663604c223a65ce53b5e6cab6a11df2670e630945d0be9caa1f7333664e7a166effda0fd25ff8116e677c37083b2d65c689266d30aee0f46c7a770860575ac9ed64750781253fb0801da57635aefa8192200c584e5965abc7da44b0f1fb42d517db1ec42cb3651345b8bfec817002bc852ef3ac9fd9a6d93f0784f8cb047b3aade6717116afd68eae14d51c21fd68a0f50c29bfa106cfd8d40af5ee622d5ca61b4466d780d027be1798035662489822764d98a9ac95ed3756060927a47a941638a46f7716dfa666e4e2f5869ed0d14c831e37693bc9b8a9b3b7110454de5749fed6035ce60e684d15192b7b387ea41e7d3c05e0e1986829b66e6920f8f74ae7f0d1a689138f96bf9375f6ae7e1cf4e3cf35421d678bc85552883ef5e01fc76ff3a0fd6c310c2b7f926f5ce4ba9dfd947814302da0f0baccdace01d49ad51b77a670461585065acfa9a90806b2af0e42b236e501076eea3d139f95562efeff102";
        String encryptString = HexUtil.encodeHexStr(encrypt(content,passwd,"AES"));
        byte[] test2 = HexUtil.decodeHex(encryptString.toCharArray());
        System.out.println("the test2 length is "+test2.length);
        byte[] decryptResult =decrypt(test2,passwd,"AES");
        System.out.println("the decryptResult length is"+decryptResult.length);
        System.out.println("the output of decryp is "+new String(decryptResult));

    }

}
class HexUtil {

    /**
     * 用于建立十六进制字符的输出的小写字符数组
     */
    private static final char[] DIGITS_LOWER = {'0', '1', '2', '3', '4', '5',
            '6', '7', '8', '9', 'a', 'b', 'c', 'd', 'e', 'f'};

    /**
     * 用于建立十六进制字符的输出的大写字符数组
     */
    private static final char[] DIGITS_UPPER = {'0', '1', '2', '3', '4', '5',
            '6', '7', '8', '9', 'A', 'B', 'C', 'D', 'E', 'F'};

    /**
     * 将字节数组转换为十六进制字符数组
     *
     * @param data byte[]
     * @return 十六进制char[]
     */
    public static char[] encodeHex(byte[] data) {
        return encodeHex(data, true);
    }

    /**
     * 将字节数组转换为十六进制字符数组
     *
     * @param data        byte[]
     * @param toLowerCase <code>true</code> 传换成小写格式 ， <code>false</code> 传换成大写格式
     * @return 十六进制char[]
     */
    public static char[] encodeHex(byte[] data, boolean toLowerCase) {
        return encodeHex(data, toLowerCase ? DIGITS_LOWER : DIGITS_UPPER);
    }

    /**
     * 将字节数组转换为十六进制字符数组
     *
     * @param data     byte[]
     * @param toDigits 用于控制输出的char[]
     * @return 十六进制char[]
     */
    protected static char[] encodeHex(byte[] data, char[] toDigits) {
        int l = data.length;
        char[] out = new char[l << 1];
        // two characters form the hex value.
        for (int i = 0, j = 0; i < l; i++) {
            out[j++] = toDigits[(0xF0 & data[i]) >>> 4];
            out[j++] = toDigits[0x0F & data[i]];
        }
        return out;
    }

    /**
     * 将字节数组转换为十六进制字符串
     *
     * @param data byte[]
     * @return 十六进制String
     */
    public static String encodeHexStr(byte[] data) {
        return encodeHexStr(data, true);
    }

    /**
     * 将字节数组转换为十六进制字符串
     *
     * @param data        byte[]
     * @param toLowerCase <code>true</code> 传换成小写格式 ， <code>false</code> 传换成大写格式
     * @return 十六进制String
     */
    public static String encodeHexStr(byte[] data, boolean toLowerCase) {
        return encodeHexStr(data, toLowerCase ? DIGITS_LOWER : DIGITS_UPPER);
    }

    /**
     * 将字节数组转换为十六进制字符串
     *
     * @param data     byte[]
     * @param toDigits 用于控制输出的char[]
     * @return 十六进制String
     */
    protected static String encodeHexStr(byte[] data, char[] toDigits) {
        return new String(encodeHex(data, toDigits));
    }

    /**
     * 将十六进制字符数组转换为字节数组
     *
     * @param data 十六进制char[]
     * @return byte[]
     * @throws RuntimeException 如果源十六进制字符数组是一个奇怪的长度，将抛出运行时异常
     */
    public static byte[] decodeHex(char[] data) {

        int len = data.length;

        if ((len & 0x01) != 0) {
            throw new RuntimeException("Odd number of characters.");
        }

        byte[] out = new byte[len >> 1];

        // two characters form the hex value.
        for (int i = 0, j = 0; j < len; i++) {
            int f = toDigit(data[j], j) << 4;
            j++;
            f = f | toDigit(data[j], j);
            j++;
            out[i] = (byte) (f & 0xFF);
        }

        return out;
    }

    /**
     * 将十六进制字符转换成一个整数
     *
     * @param ch    十六进制char
     * @param index 十六进制字符在字符数组中的位置
     * @return 一个整数
     * @throws RuntimeException 当ch不是一个合法的十六进制字符时，抛出运行时异常
     */
    protected static int toDigit(char ch, int index) {
        int digit = Character.digit(ch, 16);
        if (digit == -1) {
            throw new RuntimeException("Illegal hexadecimal character " + ch
                    + " at index " + index);
        }
        return digit;
    }
}
```