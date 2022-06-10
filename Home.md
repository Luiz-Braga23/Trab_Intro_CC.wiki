Trabalho realizado por Luiz Felipe M. Fantini _&_ Luiz Carlos Braga.

Escolhemos falar sobre a conversão de imagem RGB para Imagem Grayscale (Preto e Branco)!


**Qual a diferença entre imagem RGB e imagem preto e branco:** A imagem em RGB (Colorida) ela possui três canais de cores, sua composição em pixels é por exemplo 50x50x3, enquanto a imagem sem RGB possui apenas um canal de cor o que deixa sua composição de pixel como 50x50x1, por exemplo.

"source": [
        "#aplicando conversão básica\n",
        "#numpy\n",
        "#img_grayscale_basic = (img[ : , : ,0]+img[ : , : ,1]+img[ : , : ,2])/3\n",
        "\n",
        "#cv2\n",
        "B, G, R = cv2.split(img)\n",
        "img_grayscale_basic = (B+G+R)/3\n",
        "\n",
        "img_grayscale_basic = np.array(img_grayscale_basic, dtype=np.uint8)\n",
        "cv2_imshow(img_grayscale_basic)\n",
        "#cv2.imshow('img_grayscale_basic', img_grayscale_basic)\n",
        "#cv2.waitKey(0)\n",
        "#cv2.destroyAllWindows()"
        ]

Esta é a parte do código cujo a qual modifica o RGB da imagem, o que acontece é que são excluídos dois dos três canais de cores presentes na imagem, o que fará com que ela possui apenas um canal de cor, assim a transformando em Grayscale.