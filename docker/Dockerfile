FROM pyqlib/qlib_image_stable:stable

RUN pip install jupyterlab jupyterlab-language-pack-zh-CN
RUN pip install matplotlib mplfinance plotly

CMD ["jupyter", "lab", "--ip=0.0.0.0", "--port=8888", "--allow-root", "--ServerApp.token=''"]